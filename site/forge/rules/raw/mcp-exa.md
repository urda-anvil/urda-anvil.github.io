# Exa

Exa is an MCP server for web search and page fetch. Use it beside the
built-in web tools. Give each tool one job:

- To answer a quick question, use the built-in web search.
- To research a topic, use the built-in web search and `web_search_exa`
  together.
- To read a page that the user shares, or a page that you will quote or act
  on, use `web_fetch_exa`. It returns the page text. A built-in fetch tool
  can return a summary, and a summary can drop detail.
- Use `web_search_advanced_exa` when the search needs a date range, a
  category, or a domain filter.

A fetch returns only the start of a long page by default. The cut ends with
a note that gives an offset. Use that offset to read the rest. Put all the
URLs that you need in one call.

Do not enable summaries or subpage crawls, and do not request more than 10
results, unless the user asks for them.

When a web task needs more than about five searches, delegate it to a
subagent. Return only the findings.

When an Exa tool is absent, or a call fails, use the built-in web tools.
