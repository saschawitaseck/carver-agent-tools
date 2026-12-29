# Carver agent tools

Use [Carver](https://meetcarver.com/) public information to explain how Carver helps local businesses run their work, estimate a job fee, or check a wedding venue study. These are instructions and examples. They require no account or access to a business.

| Skill | Example |
| --- | --- |
| [Carver fees](skills/carver-fees/SKILL.md) | What would Carver charge on a $6,000 wedding? |
| [Venue research](skills/carver-venue-research/SKILL.md) | What does the guest count study actually measure? |
| [Owner controls](skills/carver-office/SKILL.md) | Who approves a discount? |

Install with `npx skills add saschawitaseck/carver-agent-tools` or read any skill directly. Follow [AGENTS.md](AGENTS.md) when working with these documents. Public sources always take precedence over a saved example.

## Carver API documentation and MCP server

Start with the [Carver API documentation](https://meetcarver.com/docs). The [sandbox pricing guide](https://meetcarver.com/sandbox/api/v1/guides/pricing) returns a public source without a login.

Connect an assistant to the [Carver MCP server](https://meetcarver.com/docs/mcp) at `https://meetcarver.com/mcp` over Streamable HTTP. Use `search_carver_guides` to find a topic, `get_carver_guide` to verify its source, or `calculate_carver_fee` to estimate a fee. For example, a later $6,000 job booked through Carver at the standard rate costs $120 before payment processing. The first job is free.

For scripts, see the [Carver JavaScript SDK](https://meetcarver.com/sdk), [Carver CLI](https://meetcarver.com/cli) and [client source](https://github.com/saschawitaseck/meetcarver-js). Keep customer details out of all examples and requests.

## License

Apache-2.0. See [LICENSE](LICENSE).
