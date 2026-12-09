# Team project: Political manipulation by bots

A multi-agent simulation in NetLogo of how bots on social media try to sway citizens politically on behalf of politicians. It was built by a team of five, each responsible for an agent type, on the course's hybrid agent template with libraries for BDI and message passing. The citizen agent was the responsibility of this repository's owner, and the bots and politicians were built by the rest of the team.

## What the assignment required

The team chose its own scenario and implemented it on the course's HybridTemplate, which gives a vertical hybrid architecture with reactive subsumption and a proactive state machine or BDI part, and libraries for beliefs and intentions, FIPA-like messages and time. The agents had to behave reactively, proactively and socially, communicating and cooperating with each other, and the work had to be integrated continuously and tested with test cases that can be switched on in the model. A project template documented the reactive, hybrid and social behaviours, each co-working situation with its messages, preferences and start and end conditions, the division of tasks, the shared variables and functions, the integration process and the test cases.

## What was built

The world is a political plane where the x axis is ideology from left to right and the y axis is conviction. Citizens have random critical thinking, emotional susceptibility and busyness, and a list of friends nearby. Their proactive part is a state machine. Offline, boredom builds up until they go online, where they read their incoming messages, work out the pull of the content from its ideology, emotion and their susceptibility, and filter it by ideological distance as a form of confirmation bias. Emotional content read by a critical thinker leads to a source check that sets how suspicious they are, and close, emotional content with high conviction and low suspicion leads them to amplify it by forwarding it to their friends. Their reactive part moves them by the influence reduced by suspicion and sends a report with an influence score back to the bot that sent the content.

Bots use the BDI library. They vote together on the most vulnerable citizen to target, adjust their targeted posts towards the content that was rated most influential, run campaigns and spread scandals and smear content for their side. Two politicians, one on the left and one on the right, handle scandals, run campaigns when needed and sometimes order their bots to throw dirt at the other side. The agents talk through messages, with politicians giving orders to their own bots, bots posting content to citizens, and citizens and bots reporting results back.

Some message names do not match between the agents. Bots send `CampaignResult` and `DirtResult` while the politicians look for `Campaign Result` and `Throw Dirt Result`, and no agent sends the targeted content and scandal results the bots wait for, so those feedback loops do not complete. These parts were left as the team wrote them.

## How it works

`HybridTemplate.nlogox` is the model with the interface, and it includes the other files. `citizens.nls`, `bots.nls` and `politician.nls` hold the three agent types, `environment.nls` and `globals.nls` set up the plane and the shared variables, `testcases.nls` holds the test cases, and `libraries` holds the course's BDI, communication, time and video libraries. `agentA.nls`, `agentB.nls` and `observer.nls` come from the course template.

## Tools

NetLogo 7.0.3 with the vid and bitmap extensions, and the course's HybridTemplate and libraries.
