# How I approached the FlowFuse assignment

## 1. What did I choose to focus on, and why?

For [Part 1](FlowFuse-platform-strategy.pdf), I decided to take a step back from knowledge graphs and look at the broader evolution of AI adoption and knowledge management in industry. I wanted to give a more macro view of how I see the market and the product evolving, the key trends and how FlowFuse can grow with all the uncertainty that comes with AI.

In particular, I wanted to show how the product can grow organically and build on itself, with each win enabling future capabilities. As customers build solutions to move and capture data, they also start building up the context that can later help them understand what to improve, both in the solutions themselves and in their industrial processes.

For [Part 2](https://github.com/tabreu8/flowfuse-take-home/issues/2), I chose a more focused feature, the AI Agent node. I know Node-RED much better than the wider FlowFuse platform. Without access to the engineering team, I felt I could go into more detail here than with some of the broader features I had in mind. I also wanted to explore what happens when an application itself needs to run an agent, triggered by an event on the factory floor.

I’d include the Agent node among the priorities for the first six months. Choosing it for this exercise doesn’t mean it would be the first thing I’d do at FlowFuse. That would require comparing several opportunities against customer demand, impact and engineering effort, which is beyond the scope of this take-home.

I included more detail in the issue than I normally would. Some of the context would usually sit in a broader product or roadmap ticket, and some of the technical questions would come up in discussions with engineering. I wanted the issue to stand on its own without those conversations or links.

## 2. What could change my answer?

Mostly, a more in-depth knowledge of FlowFuse beyond the Node-RED component, particularly on the engineering side. The technical details can greatly affect the effort involved and, in turn, how I’d prioritise the opportunities based on impact versus effort.

I’d also like to understand who FlowFuse’s customers are today, what they’re asking for and what’s coming in from potential customers. There may be more natural paths to reach similar end goals. And that’s before taking into account any higher-level strategic decisions that may already have been made that I’m unaware of.

In my first few months, I’d validate these assumptions by looking at customer implementations, incoming requests and lost opportunities, shadowing the Solutions team and working with engineering to understand what we could reuse and how much effort the different opportunities would require.

## 3. How did I use AI?

I provided my ideas and analysis, but used AI for almost every step of the process. I always started by putting forward my ideas. I then used AI as a brainstorming partner, to research the market and competitors, to challenge my assumptions and to draft the deliverables, including the mockup. I edited them myself or gave AI my notes to make the changes.

I kept most of my original ideas, particularly the strategy, structure, reasoning and how I wanted to present the argument. For example, I pushed back on narrowing the first six months to application handover and repeatable deployment. Most of the feedback I took on board was about communicating my ideas more clearly, particularly in Part 2.

**I deliberately left the deep dive into FlowFuse and the resulting iteration of the take-home until last.** I wanted to see where my own experience and analysis would take me before getting too influenced by what FlowFuse already does or appears to be planning. I then asked AI to check my proposals against the product documentation, customer stories, releases and public GitHub work. That let me validate and adjust my ideas to FlowFuse’s reality while keeping my own point of view.

For example, I’d proposed a historian. Seeing what [Tables](https://flowfuse.com/docs/application-guide/data-plane/) already covers and the [work on time-series storage](https://github.com/FlowFuse/flowfuse/pull/9379) helped me explain what I’d build on top. I treated public development work as an indication of direction, with no assumption about release dates.

## 4. How did I split my time?

**About two hours on Part 1 and two hours on Part 2 for the initial versions.** The deeper FlowFuse research and final iteration came afterwards.

For Part 1, I already had most of the ideas and analysis from past experience, so I spent most of the time trying to communicate them well and explain the rationale behind my proposal.

For Part 2, I also had most of the idea in mind. I spent some time building the mockup to validate and iterate on it. I find that seeing what I’m thinking of helps me brainstorm and then communicate the idea to others.

I worked on the details to get close to an engineering-ready issue. I wanted to explain the expected outcomes and the reasoning behind them so engineering could bring their own ideas and improvements. I also checked technical approaches, what researchers were working on, the standards being adopted and what competitors were doing to see whether my arguments held up.
