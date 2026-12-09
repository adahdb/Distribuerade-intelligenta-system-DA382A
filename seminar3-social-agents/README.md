# Seminar 3: Social agents

A written seminar assignment about agents that communicate and cooperate, applied to the citizen agent and its relation to the bots in the team project. The citizen's communication code is part of the team project, so this folder has no code of its own.

## What the assignment required

The assignment covered the speech acts the project agent uses, message code with the course's communication library for informing, requesting, replying and broadcasting, and the difference between reactive and proactive messages. It went on to cooperative distributed problem solving with task sharing, result sharing and coordination, von Martial's typology of coordination relationships, partial global planning and joint intentions. It also asked for an outcome table, a preference ranking and utility functions for the agent, and a part on bargaining. The practical part was to work out where sending and receiving belong in the hybrid architecture, and to describe the co-working situations with the neighbouring agents in the project template.

## What was done

Bots send content to citizens with its emotion, accuracy and ideological position, citizens answer with a content result containing an influence score from 0 to 10, and an amplifying citizen forwards the content to its friends. An earlier version where a citizen moved its friends directly was replaced by messages. Receiving and amplifying content are proactive and run in the ONLINE state, while the influence report is reactive and sent after the move.

The cooperation between bots and citizens was analysed as informal task sharing without a contract net, result sharing by subscribe and notify, and coordination through asynchronous messages and the citizen's state machine. In von Martial's terms the bot and citizen relation was classed as a negative relationship of incompatibility, and the citizen's amplification as a positive relationship that nobody asked for. An outcome table of the citizen's four actions against four kinds of bot posts was ranked with static utilities from 0 to 10 and with a bucket model on the incoming influence. For bargaining, a citizen and bot negotiation over the emotional level of content was proposed with the monotonic concession protocol and the Zeuthen strategy, with reasons for not choosing Rubinstein's protocol or Boulware and Conceder strategies.

## Tools

NetLogo and the course's communication library.
