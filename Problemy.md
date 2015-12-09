# Problemy
Poniżej znajdują się realizowane przez nas problemy w środowisku agentowym przy wykorzystaniu konkretnej organizacji agentowej.

## Pomiar zatłoczenia w komunikacji miejskiej
Problem wiąże się z pomiarem zatłoczenia w poszczególnych autobusach na różnych liniach. Efektem końcowym jest wygenerowanie przykładowego raportu o zatłoczeniu w danej chwili.

W tym przypadku wykorzystano hierarchiczną organizację agentów. W naszym przypadku mamy głównego agenta MAIN_AGENT, który odpowiedzialny jest za generowanie raportu, ADMINISTRATOR_AGENT, odpowiedzialnego za oczekiwanie na informacje o zatłoczeniu na konkretnej linii oraz BASIC_AGENT, czyli najniżej pod względem hierarchii położonego agenta, działającego w autobusie.
Agenci rozszerzają bazową klasę `OrganizedAgent` o klasy `LineDelegateAgent` i `BusDelegateAgent`, odpowiednio dla ADMINISTRATOR_AGENT i BASIC_AGENT. Agent główny wykorzystuje podstawową funkcjonalność klasy `OrganizedAgent`.

```java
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
```

Kontrola życia agentów oraz wykonywane przez nich kroki (operacje) znajdują się w klasie ``. Działa ona w następujący sposób:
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
                        break;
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