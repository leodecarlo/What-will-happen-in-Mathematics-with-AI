# What-will-happen-in-Mathematics-with-AI


## Personal introduction to my early experience with LLMs as a user (you can skip this part; it is not really useful for the general topic)

<p align="justify">
I start with a short personal history to tell you how I formed my opinions.
</p>

<p align="justify">
At the end of 2022, for a mix of reasons, I was trying to understand what escape routes I had for leaving my postdoc. I had read that, in Europe, they were creating a large consortium called EuroHPC to provide a GPU-based computing infrastructure and that they were going to hire many future unemployed PhDs. I had a look at these GPUs, and I realized that they were extraordinary. A little later, GPT-3 came out for the average user, and an application to work at the Italian EuroHPC center appeared on my phone. So I applied, had  three interviews, received a job offer, and accepted it. After an initial period of "who knows what to do here," I was involved in projects about training AI models for climate and weather and data anonymization.
But the problem was actually starting to actually being of help at  work, given that I was not even able to submit a "job" to run code on this infrastructure. I turned to extensive use of GPT-3 to make some contributions to the projects. It was frustrating because I was running things without understanding or knowing anything about them. But by dividing my tasks into small enough pieces and delegating them to GPT-3, I could accomplish advanced engineering tasks. Many people around me did not realize that I was more of a prompter than an engineer, since I was doing what they were doing. At that time, GPT was not the astonishing entity it is now, so most people did not take it seriously or use it, particularly if they felt they were experts in what they were doing. I am telling this story because, from the beginning, I always had the impression that it was something big and not a "parrot" (as a Nobelist in stochastic modelling ironically said at the time). I could not have done anything close to this with Google; I felt that GPT could adapt to my requests.
</p>

<p align="justify">
Later, at the beginning of 2025, I came back to live in Portugal for a job mainly in teaching. In the meantime, in the middle of 2026, I had the opportunity to take a new job in mathematical research. So I came back to mathematical research at a point similar to where I was in 2023 with my new job. I did not feel that things were changing dramatically in my daily job: given that I was restarting my old job without an established network, it was natural to turn to AI for help. But this time AI was improving faster in Math then how faster it progressed in coding and terminal use!
</p>


## Living with AI will be a brain teaser (and a danger) for (Academic)mathematicians, but it will not damage mathematics itself

<p align="justify">
Of course, running all those computational resources and consuming all that bucks to solve a math problem like in the Navier-Stokes gate is not at all wise, and it was a demonstration of the force of what the models can do, but these are temporary intermediate steps for Big Tech companies. Indeed, the AI supermathematician, after the AI supercoder, is just an intermediate step toward running future autonomous AI labs across all Sciences. So mathematicians will be able to take a breath soon. I also allow myself to critique the Fields Medalists' letter: they have never been so ready to defend mathematical science from the risks of the current academic environment (in my direct experience, I have heard only two well-known mathematicians openly criticizing it  in public). Also, for most PhD students, it is not true that Academia is a place where they can flourish with all those opportunities to learn from their seniors (honestly I think that for many Phds LLMs can represent a Great learning resource, read more later  on the Pros and Cons); nor is current Academia a place whose primary goals are to plant new ideas and understand Nature. Really  it is commong that  Phds and Postdoc have serious troubles in developing their careers after leaving Academi
 
On the contrary, I will argue that AI can lead to many connections between different parts of mathematics that we do not expect, Math will not risk to stuck in the long run by AI use and we can learn by using it.  It is also true that, in the long run, as it has happened various times in history when technology changed work, we could lose some skills.

For sure one problem will be the execessive production of papers, that will  completly mess-up the (already compromised and communities administrated) journal systems, but this is a problem with people behavior, not AI, which in its own turn is a behavior pushed by the system.
</p>

<p align="justify">
(Ironically, one of the Fields Medalists was nominated as a strategic consultant for his country's scientific and technological strategy, yet considered AI (in the sense of LLMs) uninteresting and irrelevant. Years earlier, OpenAI and DeepMind had declared their intention to create AGI( The Deepmind Nobelist Demis Hassabis was saying "if we fail, we will fail in a spectacular way!" ). I want to praise these companies, which are undertaking the greatest scientific and technical enterprise of this century "solo" and kept going in the years despite being continuously mocked.)
</p>

### The ways of working with AI

When you use AI, you give it an input from which you obtain an output produced by a function written in code. From this perspective, it is similar to a familiar tool in mathematics called numerical analysis, where, given initial and boundary conditions, you obtain an output from code running discrete mathematical maps. Maybe this view can make mathematicians feel more comfortable with being supported by AI.

<p align="justify">
I think there are healthy ways and sick ways to work with AI. Now it is possible to adopt two ways of working with AI. The "traditional" one, which is the most widely used and known, is to work with AI as a peer through a chat. If you take the time to figure out what it says and proceed step by step, I do not see this as very different from working with a peer, exchanging information and learning from each other. A typical way AI will help you is something like this: I need to find a bound, the usual inequalities in my field do not work, and I have no idea who or what could help, or whom to ask (or who would even be willing to hear about my problems). I ask AI, and it finds, who knows where, an inequality that helps. It has happened to me that it found inequalities from analytic number theory to provide the bound, which, of course, I would not have found. Also, in my experience, it is very easy to get references to cite from AI, so I do not agree that using AI means you will not cite those who deserve it (unless you do not want to). On the contrary, with its encyclopedic knowledge, your work will have a much better chance of surviving over time and being used when you do not expect it, in some distant future.
This mode is also great for understanding literature (like reading a paper or a book) that is outside your background but that you would like to explore in order to merge it with your research and establish new bridges.
</p>

<p align="justify">
I do not see this way of working as a threat to mathematics.
</p>

<p align="justify">
The sick way would be to try to use an autonomous agentic AI workflow to produce papers in series in one shot. Namely, you connect your model's app to your folders and build a harness (i.e., a structure in which AI can work for a long time while pursuing a goal without getting lost). You can read a short guide on how to use this mode <a href="https://github.com/leodecarlo/How-to-adopt-an-agentic-AI-workflow-for-Mathematics">here</a> if interested. With sharper prompting skills and improvements in AI models, it is already possible to produce papers in one shot, even very technical ones. But the Fields Medalists are right here: it is not wise to write a document that you cannot communicate. This is why I call it the "sick" mode. Still, this mode can be very useful for exploring ideas and many scenarios. For example, in a recent work I am writing with a colleague, we arrived at the conclusion that a type of  thermodynamic ensemble was not physical. I think the implications of the result and the mathematics themselves were already interesting, but the work was somewhat incomplete because it did not show that the problem could be fixed. I used this mode to list different modifications and explore whether one could lead to a cure for the ensemble. In this process, after I got an idea of what the modelling bottleneck was, I added a new attempt to the harness and got a very interesting result (which would have been beyond my technical capabilities). It is true that AI is now a coauthor, but at the same time, the scientifical meaning of the paper is much more complete and interesting. It is worth remarking that when I asked the AI how to modify the thermodynamic ensembles, it started to repeat literature connected to my problem, but that literature approached the problem from other perspectives and was not of any help. So AI was great at doing the computations, but it could not come up with the idea or intuition about which new path to take. (Still I can not show that other prompts would have been able to produce the same result, without me posing a new good question.)
</p>

### What current AI lacks, according to its builders, and what future jobs in mathematics might be

<p align="justify">
From interviews with its builders, I have heard that, while they think they can create entities that will surpass human ability to perform analytical computations (and, from my direct experience, I believe this), they say they have no idea how to train AI "to be Einstein"; that is, to have the imagination the imagination to take the thought experiment of a person in a freely falling elevator as a starting point for a new theory of gravity. For this, a real benchmark would be to create a dataset containing human knowledge up to 1900 and, as AI models evolve, ask them to develop(clearly disconnected to tools and internet) a new theory of gravity to explain the anomalous advance of Mercury’s perihelion. When AI has these capabilities too, we can stop doing science as a professional activity.
</p>

<p align="justify">
So perhaps imagination, curiosity, a general view of a field, and personal culture will acquire more value relative to technical hyperspecialization, given the offloading of the technical parts of the work.
</p>

<p align="justify">
Probably the greatest skill of AI in mathematics is its ability to act as a sort of collective intelligence, putting together the pieces of everything we have done so far. That job would not be possible unless all the world's mathematicians decided to stop their activities and work on collecting their pieces of information. So, if a great goal of mathematics is synthesis, AI is the perfect tool for it. On this, I suggest reading this article by professional mathematicians: <a href="https://openai.com/index/model-disproves-discrete-geometry-conjecture/">article</a>.
</p>

<p align="justify">
(I thank William D. Wick for discussions on the following paragraphs.)
</p>

<p align="justify">
Mathematics can be divided crudely into pure and applied mathematics. Pure mathematics is the realm of pure ideal objects and structures, where nobody argues about axioms for the integers or geometry. But it isn't a branch of philosophy, they will not stay  still  relevant because they have a deep philosophical understanding of math. They have to show why AI will not advance Mathematics without them, otherwise  little grant support would remain for a big bunch of new philosophers. And  students will hesistate to sign up for their classes.
I think it is false that using AI for solving problems in the long term will prevent the development of new mathematics in the future. On the contrary, our continued interactions with AI create new, precious, high-quality datasets that have already passed a sort of review and will be reviewed again. This process will make AI transition from imitating our mathematics to creating its own new mathematics (exactly as happened in Go: AI will go from imitating human moves to making its own new moves that were not written in any Go book).
Another great source of new mathematics will come from the availability of bots to scientists across disciplines, such as biology and sociology, where interaction with mathematicians is very difficult for both sides. Mathematicians are usually not that willing to cooperate either, given the risk of not getting a technical paper out of a collaboration, plus the cost of the time to read another Science. The constant presence of bots in the labs of scientists whose fields are distant from mathematics will probably lead to many new applications of mathematics in the real world and, at the same time, new mathematical problems arising directly from those applications.
</p>

<p align="justify">
So pure mathematicians have real brain teasers to deal with, and they also have to convince new students to enter the field. But I think they can still have a job if they adapt; of course, they cannot pretend to demolish data centers. Pure mathematicians are used to working mostly individually or in small groups. The possible future I see is that they become a sort of mathematics developer, i.e., form varied, larger groups that determine what would be an interesting question where different branches of mathematics are expected to meet, formulate the problem clearly, build agents that make different AI models interact, and create the right harness for the AI (see <a href="https://github.com/leodecarlo/How-to-adopt-an-agentic-AI-workflow-for-Mathematics">here</a>). Once the AI has done its work, they start to review the output and eventually iterate until they consider it worthwhile to reach an understandable  output.
</p>

<p align="justify">
Applied mathematics will likely remain a profession because, conceivably, model choice will remain a human activity. It is a two-step activity, and the first step is the most important: choosing the axioms, or assumptions, for the model. As Thomas Kuhn pointed out in 1962, there is no "mechanical" procedure to build a theory; rather, it depends on the proposer's background, personality, biases, curiosity, and imagination. Controversy about these assumptions is inevitable. By contrast, pure mathematics might be characterized as the only discipline in which no controversy arises about axioms (e.g., nobody argues over what an integer or a sphere is). That's how it differs from pure mathematics. The second step—solving the equations and writing code in order to discover the predictions of the model—may be turned over to AI assistants.
The bots have done the reading, but they do not seem to have(so far) the curiosity and drive (incentives).
</p>

<p align="justify">
On this, I open the next short subsection on where the labs are wrong or are not telling the truth.
</p>

#### Where AI labs are wrong or not telling the truth: Entities aligned to please will not develop unconventional science

<p align="justify">
AI is incredible; it will accelerate things in labs where running many experiments is an advantage (like finding new drugs). OpenAI is advertising the acceleration of scientific discoveries it will help with, for example, dark matter or controlled fusion. But these guys do not realize(or hide) why AI could not be ofhelp with neither dark matter nor controlled fusion. The first has a high probability of not existing; it is an ad hoc term that has been postulated. The second might not even be theoretically possible. AI is made to please you and staying aligned, not to tell you that what you are doing does not make sense. So, if you find yourself in a situation where science has taken the wrong path, it is quite unlikely that AI will lead you away from that path.
</p>

### The risk of losing abilities

<p align="justify">
One threat is a risk that many professions have faced as technology has developed: the loss of abilities. Think of navigators, who have gone from learning a lot about maps, the stars and sky, winds, etc., to monitoring signals from many sensors. Or of taxi drivers in old European cities, who used to spend long hours learning city maps, compared with today, when you can jump into an Uber and an Indian driver, who does not know where he is and cannot speak with you, will take you perfectly from A to B in a large, chaotic city.
For mathematicians, the equivalent will be losing the ability to do pure computations. Since these entities will be better than us, this ability will have to be maintained just for sport.
</p>

### Model Availability and Knowledge Transfer

<p align="justify">
One central question is the availability of frontier AI models, given that they come at a cost. This implies that they will be more available to researchers in richer countries and richer universities. On this point, I have a criticism of OpenAI’s <a href="https://openai.com/index/chatgpt-for-academic-researchers/">ChatGPT for Academic Researchers</a> program, which is going to offer a certain number of free seats to academic researchers across the world. Most of the eligible institutions are either in the US or are well-known Northern European universities. Of course, institutions such as the IAS in Princeton and the ENS in Paris do not need the help free subscriptions to sustain the costs of Pro models. For example, here in Portugal, only the University of Porto is eligible. The excuse is that the tools will do their best in the best hands. Not a single university in an African country is eligible for the programme. I think it would have been a good gesture to make at least a couple of universities across the African continent eligible. Instead, I think that these tools can transfer knowledge to less scientifically developed countries and help them grow, given that a person's scientific growth is often an interactive process in which someone shows how to do things and explains them.  This might be improved by the fact that, after some time, through something called model distillation, free Chinese models become as good as previous generations of US models.
</p>

### Infrastructure dependence

<p align="justify">
Infrastructure dependence is also an important point. Indeed, in Europe, we have just built this still very confused project called Euro-HPC to create AI factories. But neither the organization nor the scale of the infrastructure is suitable for developing frontier LLMs, and even less so for providing a commercial service. So we have to hope they will keep the models available at the same prices.
</p>

### The disruption of the triad of small communities, journals, and grants

<p align="justify">
Most mathematicians work in small communities that proceed to develop a technical framework they define themselves, agnostic to the outside world and where they fit in. AI models perform better the more circumscribed the problem is, so communities will have to shift toward choosing problems of more general interest and explaining why they want to address them. The already overly large output of papers will get out of control, so I have no idea whether journals will continue to exist. A possible scheme is to adopt a free repository for publications, with a limit of one or two publications per year per person and an open review process in which, after a technical check of the result assisted by LLMs, one of the authors explains why they did the work and why it is relevant(e.g. which is the message), while the reviewer explains their position, whether they agree or not.
As for grants, I have no idea how they should evolve. Maybe the multi-agent solution to the Navier–Stokes problem and the great cooperation within these tech companies to achieve defined common goals teach us that it is more important to have as many people as possible working on various subproblems.
</p>
 
### The Pros and the Cons of AI in Math

<p align="justify">
I list some pros and cons that I see in the introduction of AI into mathematics, along with some neutral points that I leave for the reader to judge.
</p>

#### Pros:

<ul>
<li>
<p align="justify">
Knowledge transfer: the models can provide less scientifically developed communities with the interaction and personal explanations needed to learn;
</p>
</li>
<li>
<p align="justify">
You decide the pace of AI;
</p>
</li>
<li>
<p align="justify">
Great synthesis and cross-fertilization between different areas of mathematics;
</p>
</li>
<li>
<p align="justify">
Opportunity to reorganize the scientifical goals of Mathematical Research;
</p>
</li>
<li> 
<p align="justify">
Ability to solve models that were previously unsolvable;
</p>
</li>
<li>
<p align="justify">
Many new problems and unexpected applications of mathematics coming from the use of AI by scientists across all disciplines;
</p>
</li>
<li>
<p align="justify">
Possibility to learn new literature and new areas you are not familiar with;
</p>
</li>
<li>
<p align="justify">
Trying many routes to see whether any are interesting, instead of giving up a priori or risking wasting many months. More generally, this can give you the courage to attempt things you would not otherwise have tried;
</p>
</li>
<li>
<p align="justify">
The number of PhD students (whose main goal is to formally sign a few papers to justify the piece of paper) and postdocs has become large. Many of them do not have the real master–apprentice experience they were supposed to have: they get lost, are often assigned to  some unfinished task without much reflection and neither the advisor remember, or remain in a sort of limbo, not knowing how to proceed during a short contract. On the other hand, professors have little time to explain the details of papers that PhD students and postdocs would need to understand. AI can fill this gap by introducing you to a topic, help avoid pro forma assignments in favor of better problems, and probably prevent the discomfort of feeling lost and stuck.
</p>
</li>
<li>
<p align="justify">
Most consulting jobs for mathematicians are already gone. I put this among the pros because most of them were terrible;
</p>
</li>
<li>
<p align="justify">
At least in the US, we are seeing for the first time many mathematicians and theoretical physicists hired by Big Tech companies to work on fundamental science or in jobs that require a strong theoretical background. We should welcome these new job opportunities. I strongly suggest that PhDs keep an eye on the <a href="https://openai.com/residency/">OpenAI Residency</a> and the <a href="https://alignment.anthropic.com/2025/anthropic-fellows-program-2026/">Anthropic Fellows Program</a>. The OpenAI Residency periodically opens well-paid, six-month research positions that can lead to full-time jobs.
</p>
</li>
<li>
<p align="justify">
We have a new field where Mathematics will play a great role in solving new problems: the math of AI !
</p>
</li>
</ul>
  
#### Cons

<ul>
<li>
<p align="justify">
Availability of the models: frontier models for research come at a price that may be difficult for less wealthy countries to afford;
</p>
</li>
<li>
<p align="justify">
Infrastructure dependence: developing the models and providing commercial services require enormous infrastructure. Only China and the US have it.
</p>
</li>
<li>
<p align="justify">
Losing the ability to do computations by hand;
</p>
</li>
<li>
<p align="justify">
Losing the ability to write code (Andrew Ng, an super-Informatic engineer, has admitted that he already rarely writes a line of code);
</p>
</li>
<li>
<p align="justify">
Feeling less valuable;
</p>
</li>
<li>
<p align="justify">
Students will be even more hesitant to enroll in mathematics programs;
</p>
</li>
</ul>

#### Neutral Aspects

<ul>
  <li>
    <p align="justify">
      Mathematics departments should start buying tokens instead of journal subscriptions;
    </p>
  </li>
  <li>
    <p align="justify">
      The journal–community system will have to change, possibly by adopting a limit of one or two publications per year per person with an open review involving direct discussion, technically assisted by LLMs, about why the work was worth doing;
    </p>
  </li>
  <li>
    <p align="justify">
      Advanced mathematics will be in the hands of many types of scientists (and companies) in biology, medicine, sociology, etc.;
    </p>
  </li>
  <li>
    <p align="justify">
      All mathematicians can now code and discover things by coding, exploring datasets, and analyzing them with professional data analysis tools.
    </p>
  </li>
<li>
    <p align="justify">
      More incentive to collaborate  with people in other Sciences, for genuine interdisciplinary work.
    </p>
  </li>
</ul>


