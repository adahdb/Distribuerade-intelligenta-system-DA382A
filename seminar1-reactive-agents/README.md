# Seminar 1: Reactive agents

A written seminar assignment about reactive agents, with a NetLogo model adapted from the Models Library. The agent in focus is the citizen from the team project, a person on a political plane who reacts to influence by moving.

## What the assignment required

The theory part asked for a description of the citizen as a reactive agent, with its environment, percepts, actuators and reactive actions, and for the environment as a finite state machine with states, events, transitions and example runs. It also covered purely reflex and model-based reflex agents, a state machine for Steels' Mars explorer, Brooks' subsumption architecture with prioritised behaviours and pseudo-code, and a state machine mixing reflex and model-based behaviour. The practical part was to pick a model with reactive agents from the NetLogo Models Library, explain why its agents are reactive, adapt it to the project's agent type and record it running, and then implement the citizen's reflex behaviours in the course's template with subsumption or a state machine.

## What was built

The citizen's environment is a plane where the x axis is ideology from left to right and the y axis is conviction. Its only percept is an incoming influence value together with its own position, critical thinking and emotional susceptibility, and its only actuator is moving. The subsumption design puts, from highest priority, moving on influence, staying inside the edge of the world, conviction growth and idling.

The library model chosen was Schelling's Segregation model, because its agents move until enough of their neighbours are like them, which resembles how citizens cluster politically, and because every rule is a direct condition and action recalculated each tick. The adaptation colours the background as a political spectrum, with blue on the left, red on the right and white in the middle, and draws the agents as blue and red people. The segregation rules, sliders and plots are the original model's.

## How it works

`segregation-political-spectrum.nlogox` is the adapted model. It keeps the Segregation model's setup, go loop, happiness rule and plots, and adds a procedure that paints the political spectrum on the patches. The model is based on Uri Wilensky's Segregation model from the NetLogo Models Library, licensed under CC BY-NC-SA 3.0, and keeps its credits and licence.

## Tools

NetLogo 7.0.3.
