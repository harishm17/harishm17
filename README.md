## Hi, I'm Harish

I'm a software engineer in the San Francisco Bay Area. I build AI agents and the code that checks their work: in each project below a model reads or writes, and code decides what gets through.

Until November 2026 I was at [Purgo AI](https://www.purgo.ai/), on a multi-agent LangGraph system that turns a data team's ticket into PySpark, SQL and dbt code. I worked on the whole agent: retrieval, context engineering, prompts, orchestration and evals.

[harishmanoharan.com](https://harishmanoharan.com?ref=github-readme) · [Resume](https://harishmanoharan.com/HarishManoharan.pdf?ref=github-readme) · [LinkedIn](https://www.linkedin.com/in/harishm17/) · [Email](mailto:harish_manoharan@outlook.com)

### At Purgo AI, 2025–26

**Designing retrieval and code review for a data-engineering agent**

I designed the agent's retrieval: the pipeline that picks the few tables the LLM sees out of hundreds. Its hard case is a table the ticket needs but never mentions, so my fix follows the dbt lineage of the models the ticket does name. On a benchmark of 103 real tickets it cut missed tables from 79 to 24, with no extra LLM call. I also built several of the checks in the loop that reviews the agent's code.

**Testing LLMs and Databricks platforms for regulated use**

I built both products end to end. Life-sciences companies use them to validate an AI model or a Databricks platform before regulated (GxP) work. Each run ends in a report the customer signs for its auditors.

### Projects

The first three are live, and all four are open source. [All my work, with results](https://harishmanoharan.com/work/?ref=github-readme), is on my site.

<table>
  <tr>
    <td width="44%" valign="top"><a href="https://readablestem.com"><img src="images/readablestem.png" alt="ReadableSTEM's demo page: equations from a physics section, each with what a screen reader says from the PDF and from the web page."></a></td>
    <td valign="top"><b><a href="https://readablestem.com">ReadableSTEM</a></b><br>
    Turns STEM course PDFs into web pages a screen reader can read, equations included. A vision model reads each page, and code checks its reading against the PDF's own text. The latest test found a serious error on 1 of 170 typed course pages, and all six tests together on 23 of 840.<br>
    <a href="https://readablestem.com/demo/compare">Demo</a> · <a href="https://readablestem.com/limits#accuracy">Test results</a> · <a href="https://github.com/harishm17/readablestem">Source</a></td>
  </tr>
</table>

<table>
  <tr>
    <td width="44%" valign="top"><a href="https://studymargins.com"><img src="images/margins.png" alt="Margins' Today page for a sample course: 16 days to the exam, and today's reviews and new topic with the minutes each takes."></a></td>
    <td valign="top"><b><a href="https://studymargins.com">Margins</a></b><br>
    A study app that makes you try before it helps, built on your own course files. The tutor's hint level is enforced in server code, and scripted students test whether it gives the answer away: <a href="https://github.com/harishm17/margins/blob/main/evals/results/2026-11-02-practice-final-rerun.md">0 of 172 replies did</a>.<br>
    <a href="https://studymargins.com/evaluation">Evaluation</a> · <a href="https://github.com/harishm17/margins">Source</a></td>
  </tr>
</table>

<table>
  <tr>
    <td width="44%" valign="top"><a href="https://holdbrief.com"><img src="images/holdbrief.png" alt="Holdbrief's page for NVIDIA in the public demo: the price, the stance with its reason, and what changed."></a></td>
    <td valign="top"><b><a href="https://holdbrief.com">Holdbrief</a></b><br>
    A daily brief on the US and Indian stocks you follow. Code sets every number and call, an LLM writes the explanation, and a checker removes any sentence it can't trace to the facts.<br>
    <a href="https://holdbrief.com/today">Live demo</a> · <a href="https://github.com/harishm17/holdbrief">Source</a></td>
  </tr>
</table>

**[Sign-Off](https://github.com/harishm17/personal-agent-hack)** is a shopping agent that buys only within limits an approver has signed on their phone. Changing a limit, a pick or a price breaks the signature. It won the Superlinked track at the tokens& Personal Agents Hackathon (November 2026).

### Background

M.S. in computer science, UT Dallas (2026). Dual degree in biological sciences and data science, IIT Madras (2024), with a master's thesis at The Jackson Laboratory.

Outside work: hackathons (third of about 40 teams at the Kane CLI Hackathon by TestMu AI, October 2026), hiking, table tennis, and chess on [Lichess](https://lichess.org/@/harishm17) and [Chess.com](https://www.chess.com/member/pika_pika17).
