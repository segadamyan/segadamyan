# Sergey Adamyan

Senior Software Engineer at Cisco · Yerevan, Armenia

I lead agentic AI projects for engineering teams. I work on how agents choose tools, recover after interruptions and show the evidence behind an answer.

[Portfolio](https://segadamyan.github.io/) · [LinkedIn](https://www.linkedin.com/in/sergey-adamyan/)

## Selected projects

### [Armenian Tax MCP](https://github.com/segadamyan/armenian-tax-mcp)

**What if the agent finds the right article in the wrong edition?**

I built a read-only MCP server that searches the Armenian Tax Code in Armenian and links each result to a specific ARLIS edition. If the index cannot establish which edition applies, the tool reports a coverage gap.

[Retrieval and date-boundary tests](https://github.com/segadamyan/armenian-tax-mcp/blob/main/tests/test_retrieval.py) · [MCP client tests](https://github.com/segadamyan/armenian-tax-mcp/blob/main/tests/test_mcp.py)

### [ASOS Agent](https://github.com/segadamyan/asos-agent)

**When is delegating to another agent worth the extra calls?**

ASOS routes tasks to specialist agents. I integrated Humanity’s Last Exam, extended the MMLU-Redux runner and added instrumentation to compare answers, latency, tool calls and errors across runs.

[Benchmark instrumentation](https://github.com/segadamyan/asos-agent/commit/43c7570) · [Evaluation code](https://github.com/segadamyan/asos-agent/tree/main/src/benchmarks)
