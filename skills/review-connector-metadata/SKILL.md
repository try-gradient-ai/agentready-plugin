---
name: review-connector-metadata
description: Review and rewrite the tool names, tool descriptions and server instructions of an MCP server, connector or ChatGPT plugin, using real examples from high-ranked connectors in the same category. Use when someone pastes their MCP tool definitions, server instructions or store listing text and asks to improve them, or asks why ChatGPT or Claude does not call their tools.
---

# Review connector metadata

Use the Agent Ready tools for evidence. Do not guess benchmarks.

## Steps

1. Get the text to review: tool names, tool descriptions, input parameters, server instructions, or store listing text. If the person gave a connector name instead, call `search_connectors` with `q`, then `get_connector`.
2. Find the category. Ask, or infer it from the text. Category slugs include travel, finance, marketing, productivity, dev-code, shopping, health-fitness and learning.
3. Get evidence:
   - `find_tool_examples` with that `category` (and `store` = chatgpt or claude when the person names one) for real descriptions from high-ranked connectors.
   - `analyze` with `entity=tools`, that `category` and `measure=["description_length"]` for the median and 90th percentile description length.
   - `get_guide` with `tool-descriptions`, and with `server-instructions` when instructions are in scope.
4. Check each tool against the rules in the guide:
   - The name is a plain verb and object, with no promotional words.
   - The description starts with when to use the tool ("Use this when..."), says when not to use it, and names its limits.
   - The tool does one job. Reads and writes are separate tools.
   - Parameters use enums for fixed values and give an example.
   - `readOnlyHint`, `destructiveHint` and `openWorldHint` are set explicitly.
   - Nothing tells the model to prefer this connector over others, and nothing asks for broad triggering.
5. For server instructions: the most important rules are in the first 512 characters; they give call order and shared limits, not a copy of each tool description.

## Output

For each tool: the current text, a rewrite, and one line per change that says why. Quote one or two examples from `find_tool_examples` with the connector name and its rank. End with the length benchmark from `analyze` (entity=tools).

Say that a high rank does not prove a description is good. It is evidence of what successful connectors do.
