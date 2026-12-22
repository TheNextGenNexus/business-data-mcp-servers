# business-data-mcp-servers

MCP servers for business data, lead generation, legal research, and HR analytics — powered by [nexgendata](https://apify.com/nexgendata?fpr=2ayu9b) on Apify.

## MCP Servers


### [Google Maps MCP Server](./servers/google-maps-mcp-server/)

Search local businesses, generate leads, and validate emails via Google Maps data

**Tools:** `search_local_businesses`, `generate_leads`, `validate_emails`

**Install:** `npx @nexgendata/google-maps-mcp-server`

### [Legal Research MCP Server](./servers/legal-mcp-server/)

Search court records, patents, and trademarks for legal research

**Tools:** `search_court_records`, `search_patents`, `search_trademarks`

**Install:** `npx @nexgendata/legal-mcp-server`

### [HR & Compensation MCP Server](./servers/hr-compensation-mcp-server/)

Search H1B visa salaries, salary benchmarks, and job market data

**Tools:** `search_h1b_salaries`, `get_salary_benchmarks`, `analyze_compensation`, `search_job_market`, `get_company_salary_data`

**Install:** `npx @nexgendata/hr-compensation-mcp-server`


## Quick Start

Each server can be installed independently:

```bash
# Pick the server you need
npx @nexgendata/<server-name>
```

Then add it to your Claude Desktop or Cline configuration.

## About nexgendata

NexGenData publishes [hundreds of public data tools in the NexGenData store on Apify](https://apify.com/nexgendata?fpr=2ayu9b), including 41 MCP servers for AI agent integration. Our tools cover social media, business data, web intelligence, finance, e-commerce, and more.

- **Blog:** [thenextgennexus.com](https://thenextgennexus.com)
- **Apify Store:** [apify.com/nexgendata](https://apify.com/nexgendata?fpr=2ayu9b)
- **RapidAPI:** [rapidapi.com/rubymoonshot](https://rapidapi.com/user/rubymoonshot)

## License

MIT
