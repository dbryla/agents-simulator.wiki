# Problemy
Poniżej znajdują się realizowane przez nas problemy w środowisku agentowym przy wykorzystaniu konkretnej organizacji agentowej.

## Pomiar zatłoczenia w komunikacji miejskiej
Problem wiąże się z pomiarem zatłoczenia w poszczególnych autobusach na różnych liniach. Efektem końcowym jest wygenerowanie przykładowego raportu o zatłoczeniu w danej chwili.

### Organizacja agentów

W tym przypadku wykorzystano hierarchiczną organizację agentów. W naszym przypadku mamy głównego agenta MAIN_AGENT, który odpowiedzialny jest za generowanie raportu, ADMINISTRATOR_AGENT, odpowiedzialnego za oczekiwanie na informacje o zatłoczeniu na konkretnej linii oraz BASIC_AGENT, czyli najniżej pod względem hierarchii położonego agenta, działającego w autobusie.
Agenci rozszerzają bazową klasę `OrganizedAgent` o klasy `LineDelegateAgent` i `BusDelegateAgent`, odpowiednio dla ADMINISTRATOR_AGENT i BASIC_AGENT. Agent główny wykorzystuje podstawową funkcjonalność klasy `OrganizedAgent`.

```java
public class LineDelegateAgent extends OrganizedAgent {
    private final int lineNum;
    private final String workersGroup;
    private final String role;

    public LineDelegateAgent(OrganizationType organization, String workersGroup, String role, int lineNum);
    public String getWorkersGroup();
    public int getLineNum();
    @Override
    public void activate() {
        super.activate();
        if (!createGroupIfAbsent(organization.toString(), workersGroup)) {
            requestRole(organization.toString(), workersGroup, role);
        }
    }
}

public class BusDelegateAgent extends OrganizedAgent {
    private final int myBusId;
    private final String group;
    private final String role;

    public BusDelegateAgent(OrganizationType organization, String group, String role, int myBusId);
    public int getMyBusId();
    @Override
    public void activate() {
        super.activate();
        if (!createGroupIfAbsent(organization.toString(), group)) {
            requestRole(organization.toString(), group, role);
        }
    }
}
```

Kontrola życia agentów oraz wykonywane przez nich kroki (operacje) znajdują się w klasie `HierarchicalOrganization`. Działa ona w następujący sposób:
```java
public class HierarchicalOrganization extends Organization {

    @Override
    public void communicate(OrganizedAgent agent) {
        if (agent.getRole().equals(MAIN_AGENT)) {
            // COMMUNICATION
            List<Message> results = agent.broadcastMessageWithRoleAndWaitForReplies(TYPE.toString(),
                                                                        Groups.NONE.toString(),
                                                                        ADMINISTRATOR_AGENT,
                                                                        new CommonMessage(CommonMessage.Type.WORK),
                                                                        MAIN_AGENT, 60000);
            agent.broadcastMessage(TYPE.toString(), Groups.NONE.toString(), ADMINISTRATOR_AGENT,
                                    new CommonMessage(CommonMessage.Type.DIE));
            // WORK
            Step step = listOfSteps.get(listOfSteps.size() - 1);
            // RESULTS
            Object finalResult = step.doIt(jsonBuilder.toString());
            problem.announceResult(finalResult);
        }
        else if (agent.getRole().contains(ADMINISTRATOR_AGENT)) {
            while (true) {
                // get message...
                switch (message.type) {
                    case WORK:
                        // send request to BASIC_AGENT's and gather result
                        // perform step and send result
                    case DIE:
                        // finish working
                }
            }
        }
        else {
            while (true) {
                // get message...
                switch (message.type) {
                    case WORK:
                        // perform step and send result
                    case DIE:
                        // finish working
                }
            }
        }
    }
}
```

### Definicja problemu

Problem zdefiniowany jest w postaci kroków, które należy wykonać, aby uzyskać końcowy rezultat. Oczywiście, biorąc pod uwagę organizację agentów, każdy agent wykonuje inny krok. Poniżej kod klasy `PublicTransport` odpowiedzialnej za realizację naszego zagadnienia:

```java
public class PublicTransport implements Problem {
    //...

    public PublicTransport() {
        STEPS.add(data -> {
            //count number of passengers in a bus and return it
            Bus bus = BusManager.getBusById(Integer.valueOf(data));
            return "{ \"numOfPassengers\": " + bus.getNumOfPassengers() + ", \"capacity\": " + bus.getCapacity() + "}";
        });
        STEPS.add(data -> {
            //gather info about buses on line and return it
            double sumOfOvercrowdingOnLine = 0;
            try {
                JsonNode tree = OBJECT_MAPPER.readTree(data).get("data");
                Iterator<JsonNode> treeElements = tree.getElements();
                JsonNode node = treeElements.next();
                int lineNum = node.get("lineNum").getIntValue();
                int numOfBuses = node.get("numOfBuses").getIntValue();
                while (treeElements.hasNext()) {
                    node = treeElements.next();
                    sumOfOvercrowdingOnLine += new Double(node.get("numOfPassengers").getIntValue())
                                                        / node.get("capacity").getIntValue();
                }
                return "{ \"lineNum\": " + lineNum + ", \"overcrowding\": " + sumOfOvercrowdingOnLine / numOfBuses  + "}";
            } catch (IOException e) {
                e.printStackTrace();
                return null;
            }
        });
        STEPS.add(data -> {
            //gather all info from bus lines and prepare overall report
            double totalOvercrowding = 0.0;
            double highestOvercrowding = 0.0;
            int lineWithHighestOvercrowding = 0;
            int linesNum = 0;
            try {
                JsonNode tree = OBJECT_MAPPER.readTree(data).get("data");
                Iterator<JsonNode> treeElements = tree.getElements();
                while (treeElements.hasNext()) {
                    JsonNode node = treeElements.next();
                    double overcrowding = node.get("overcrowding").getDoubleValue();
                    if (overcrowding > highestOvercrowding) {
                        lineWithHighestOvercrowding = node.get("lineNum").getIntValue();
                        highestOvercrowding = overcrowding;
                    }
                    totalOvercrowding += overcrowding;
                    linesNum++;
                }
                StringBuilder result = new StringBuilder("\n\n----- REPORT OF SCAN -----\n");
                result.append("Average overcrowding: ");
                result.append(totalOvercrowding / linesNum);
                result.append("\n");
                result.append("Highest overcrowding: ");
                result.append(highestOvercrowding);
                result.append(" on line number: ");
                result.append(lineWithHighestOvercrowding);
                result.append("\n\n");
                return OBJECT_MAPPER.writeValueAsString(result);
            } catch (IOException e) {
                e.printStackTrace();
                return null;
            }
        });
    }

    //...
}
```


## Monitorowanie aktywności radiowozów policji
Problem wiąże się z pomiarem aktywności radiowozów policji w danej dzielnicy Krakowa. Efektem końcowym jest możliwość odpytania agenta o fakt, czy na jego ulicy znajduje się radiowóz.

### Organizacja agentów

W tym przypadku wykorzystano organizację agentów - koalicję. Wedle definicji, każdy agent w koalicji wykonuje tę samą czynność. Agenci zrzeszeni są w grupy (koalicje). Nie ma tu żadnej struktury, każdy agent jest równy innemu i każdy generuje końcową odpowiedź w ramach swojej pracy.
Agenci wykorzystują jedynie podstawową funkcjonalność klasy `OrganizedAgent`.

Kontrola życia agentów oraz wykonywane przez nich krok znajdują się w klasie `CoalitionOrganization`. Działa ona w następujący sposób:
```java
public class CoalitionOrganization extends Organization {

    @Override
    public void communicate(OrganizedAgent agent) {
        Iterator<Step> stepIterator = problem.getListOfSteps().iterator();
        String result = stepIterator.next().doIt(agent.getGroup());
        if (result != null) {
            String finalResult = stepIterator.next().doIt(result);
            problem.announceResult(
                    String.format("Report for district %s: Street %s is %spatrolled.",
                            agent.getGroup(),
                            result,
                            finalResult.equals("true") ? "" : "not "));
        }
    }
}
```

### Definicja problemu

Problem zdefiniowany jest w postaci jednego kroku, który wykonuje każdy agent, aby uzyskać końcowy rezultat. Poniżej kod klasy `PatrolledArea` odpowiedzialnej za realizację naszego zagadnienia:

```java
public class PatrolledArea implements Problem {
    //...

    public PatrolledArea() {
        STEPS.add(data -> {
            //get unhandled street...
            city.getArea(data).getRemainingStreet()
        });
        STEPS.add(data -> {
            //... and check for patrol
        });
        //...     
    }

    //...
}
```

##Poszukiwanie zaginionych
Problem związany jest z poszukiwaniem zaginionych (w górach/mieście/po katastrofie). Poszukiwanie odbywa się w 3 drużynach poszukiwawczych o określonych rozmiarach. Drużyny komunikują się ze sobą, jeśli którejś udało się znaleźć jakiegoś zaginionego.
###Organizacja agentów
Wykorzystana organizacja to federacja. Drużyny mają swoich dwódców, którzy komunikują się z innymi drużynami, natomiast zwykli ratownicy nie mają takich możliwości.