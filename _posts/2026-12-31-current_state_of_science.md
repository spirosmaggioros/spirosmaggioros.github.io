---
layout: blog_post
title: Open research is dead - What comes next?
slug: thoughts-on-cs
---


Open research is officially dead, buried by the companies that built their
empires on it.


This year was very different from what I expected. I knew that science would
accelerate, but I never expected OpenAI and Anthropic to completely annihilate
academia and research. I am extremely aggrieved by the stance of the aforementioned
companies whose CEOs can't wait to make huge advancements in sciences like
<a href="https://www.anthropic.com/conjectures">biology and medicine</a> stealing everyone's data and taking all the credit, while
<a href="https://www.anthropic.com/news/position-open-weights-models">keeping their work private</a>.
We operate in a society where researchers make their work publicly available, just for big AI companies 
to build on without crediting it or even advancing the field via peer reviewed publications.


The vast majority of my peers heavily use LLMs to construct, implement and validate ideas.
In some fields like mathematics or computer science theory, this is kind of mandatory,
otherwise they will fall behind due to the current
accelerated publication process. Over the last couple of months, Anthropic and OpenAI 
have released a ton of white papers claiming solutions to many difficult math problems.
This shook up the field of mathematics as, immediately after, many PhD students 
released white papers on unsolved problems solely citing frontier LLMs for the
solution, without understanding the process or the validity of it.


On September 8, OpenAI proposed a solution to the Navier-Stokes problem,
right after Tristan Buckmaster <a href="https://en.wikipedia.org/wiki/Navier%E2%80%93Stokes_priority_controversy">
solved a special case of Navier-Stokes</a>.
Buckmaster also posted a letter accusing OpenAI of stealing his Codex data 
and that an OpenAI researcher made career threats for him posting the work.
On December 12 Martin Steinegger, a co-author of DeepMind's AlphaFold, <a
href="https://lnkd.in/p/di9wJHVZ">said</a> that
he received unsolicited emails from Anthropic employees about research ideas that 
his team only discussed in Claude.


In early 2024, Anthropic started <a href="https://en.wikipedia.org/wiki/Project_Panama">Project Panama</a>,
a destructive book scanning operation to develop a dataset of books for LLM pre-training. Anthropic used
pirated books and was sued, paying 1.5 billion dollars in a settlement. This is
just one incident of how these companies steal data. In the beginning, we 
thought that our data were safe. We have licenses, laws and ethics. Right?
Some people might believe that transformers will "reason" a bit more and solve our life
problems as well. Wake up and understand that all problems are solved using
**currently available information** and obviously loads of compute that we will
never ever have access to.


No amount can buy that kind of data. Code repositories on
GitHub, StackOverflow Q&As, Wikipedia, Reddit, etc. Many open source
projects <a href="https://github.com/jhengy/content-aggregator/issues/350">died because of that</a>,
as their only source of income was people
visiting their documentation and donating a small amount of money. Now this is
gone, as the documentation of every open-source project exist in pre-training datasets.
People just prompt an LLM and get the information they need in a matter of
seconds, though they forget how this is possible in the first place.


While we were skeptical in the beginning, now everyone seems to support this new
way of research. Every PhD student is trying to publish at big conferences like 
NeurIPS, ICLR, CVPR, etc. We went from just under 5,000 submissions in 2023 to 
40,000 in 2026 at ICLR. The field of computer science is SATURATED, peer review will fail as well.
These conferences are basically forced to incorporate LLMs for the review
process. LLMs conceptualize, implement, write the paper and now **review it in
the end**. A proposed <a href="https://lnkd.in/p/dDW-dB7U">submission fee</a> won't solve these issues. 
It looks like the majority of people went in this field to feel important or to have a high
income, and there's nothing wrong with that, but I am tired of them saying that
we have to adapt and work hard to make our work publicly available just for big companies
to use for their own benefits. Some researchers just don't really care.


Doing this job has been a dream of mine since I was 10, suddenly I see people talking about adaptation
because, apparently, other researchers using LLMs can do my work 1000x more efficiently. Really now?
I feel sorry for everyone thinking this way. I always supported open science and enjoyed
collaborating with others, making our work publicly available and feeling
blessed to help the community. Now, the community doesn't value my work,
everyone thinks that they can replicate it in a second. Let me tell you: you
could be able to replicate frontier LLMs too, if you had their data and compute.


In conclusion, me and my supervisor from CBICA decided to make our future 2-8B multi-modal
foundation model (Brain2Vec V2) weights and code closed source, following the
steps of the **top companies in the world**. Though, we will publish a technical paper.
Users will be able to perform inference via our <a
href="https://neuroimagingchart.com">cloud and desktop application</a> only. I will also pivot from GitHub due 
to safety concerns, most probably on codeberg or a self-hosted gitlab. When our field
finally catches a break, I will return to my normal state. Until then, we have to
make serious adjustments. It's not a one-sided fight.

31/12/2026,  
Spiros.
