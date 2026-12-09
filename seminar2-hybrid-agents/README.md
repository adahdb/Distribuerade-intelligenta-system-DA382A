# Seminar 2: Hybrid agents

A written seminar assignment about hybrid agents that combine reactive and proactive behaviour, with three NetLogo models. Two of them implement the same thieves and police example with two different layered architectures, and the third is the team project's citizen as a hybrid agent.

## What the assignment required

The theory part covered practical reasoning with deliberation and means-ends reasoning, a STRIPS plan in the blocks world, the BDI control loop, proactive behaviours of the project agent described with BDI and a state machine, and the difference between horizontally and vertically layered architectures. The thieves and police example from the lecture had to be implemented in NetLogo twice, once with horizontal layers and once with a vertical two-pass architecture. Thieves walk to a safe zone A and flee from the police, an arrested thief goes to prison and waits before returning to A, and at A a thief flips a coin to go on to zone B or C, while the police are simple reflex agents. Finally the project agent was to be designed and implemented with a vertical two-pass architecture, recorded on video and reflected on.

## What was built

In the horizontal version both layers run every tick and each makes its own suggestion. The reactive layer suggests going to prison, escaping or walking, the proactive layer suggests choosing between B and C or returning to A, and a mediator lets reactive emergencies win before the proactive choices and finally the reactive walking. In the vertical version control passes once up and once down. The reactive layer only senses and reports a status such as arrested, police nearby or safe, and the proactive layer passes emergencies straight through and otherwise handles the prison wait, the coin flip at A and waiting at the goal. The police chase the nearest thief outside the safe zones. The conclusion was that the vertical two-pass design fits the project agent best, with a clear chain of command between the layers.

The citizen agent has a proactive layer that is a state machine with the states OFFLINE, ONLINE, SOURCE_CHECK and AMPLIFY. Boredom builds up while offline until the citizen goes online for a session whose length depends on how busy it is. Online it receives content, calculates the ideological pull and filters it by ideological distance, and emotional content checked by a critical thinker leads to SOURCE_CHECK, which sets how suspicious the citizen is, while close and emotional content with high conviction and low suspicion leads to AMPLIFY. The reactive layer moves the citizen on the plane by the incoming influence reduced by its suspicion, and the layers share the influence and the current state through agent variables.

## How it works

`thieves-and-police-horizontal.nlogox` and `thieves-and-police-vertical.nlogox` are the two versions of the example, and `citizen-hybrid-agent.nlogox` is the citizen. Each is a standalone NetLogo model.

## Tools

NetLogo 7.0.3.
