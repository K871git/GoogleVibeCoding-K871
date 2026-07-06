# Concepts and explanations.
-- Agentic Engineering
-- Context Engineering :
Six types of context : 
-- Instructions : Defining the Agents core boundries and persona.
-- Knowledge    : API, Software Architecture Diagrams, Databse, Style guides, 
-- Memory       : stopping the endless trials and error loops in Vibe coding (in context of not knowing coding and BTS of it)
                : because memory give access to the Agend about short-term session logs which ended before prompts and also about long term project state
-- Examples     : It gives the agent about reference pattern about producing good code and also show the reference of good code from repo and it does not start from scratch.

-- Tools and Guardrials : Tools are exact API's, CLI's or file system that agent phisically allows to touch.
                        : and guardrials are the interceptors.
                        (If agent is tries to delete an database to solve storage issue then well educated or trained guardrial catch that intent and stops it.)
    [so developer need to seperate the static context from dynamic context]

** static context is the information that is already lodaded in AI's brain for that project.
so if i copy all the repo and diagrams and paste it into static context that produces new issue called Context Rot.

if LLM is trained on the big data i mean millions of tokens and then i give the entire project to the LLM then out of the sheer volume of the tokens provided already, the user tokens get out as noises so i causes the errors that completly out of the context for the project, thats why it is very important to write the Dynamic context

**Factory Model** :
As a developers we are focusing on the developing machines that produces the output so the code is the only byproduct of the system. example in factory where engineers fix the machines so these machines will work perfectly and make an perfect car and engineers take care of the machines, QA, and other dept machines so car came out perfectly. As a engineer i wanna look at the anatomy of the model, not think the LLM is the system, it is just an part of that system: so agent is the model + harness system.

**Agent Drift** : agent loses its main plot and goes into the bad logic.

By optimizing the context, the middleware translators and the tool definations. by doing this the team of one model achive from position 30 to 5, just by upgrading the harnessing around it. Developer should care about the AI model hallucinating.
Model is the raw engine, harnessing that model provides the steering wheel, gears, breaks etc so car functions well.
Based on operation developers do there are two types : conductor and orchastrator.

Conductor mode is direct interaction of line by line debugging of code by the agent while developer review it. where
orchastrator mode is the give the commands to the tools and then wait for long response then review it, it is for massive system.

so switching between these modes developer usually face of the problem called the 80% problem. 
so agent produces almost 80% of the boilerplate code of the project and remeaning 20% is what the edge cases, specific business logic, the subtle system integration, where developer need to know the underhood of the system that model is not possesed yet.

AI is not taking job, it just make automate the 80% of the architecture and free human to focus on the remeaning 20% of the work where truly knowledge of architecture judgement is required.

So finally transition from vibe coding to Agentic engineering is essentials in upcoming world. need to focus on the token economy : capital expanditure CapEx : upfront cost to build and operational expenditure OpEx : ongoing cost to run and maintain the system so 
Vibe Coding is low CapEx but high OpEx : low time to develop code but dificult to maintain
Agentic Coding is high CapEx but low OpEx : significant work to develop code but easy to maintain and structure later.

so via vibe coding you built an app but later it become very hard to maintain and burn tokens to validate it and remove the bugs and errors.
but agentic coding you put significant hours on engineering and setting the stuff in .nd files and built an context, that later ship the feature and code in no time and later you can optimize the OpEx later via Intelligent Model Routing and it burns very low tokens.
