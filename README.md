# @n8n-dev/n8n-nodes-amazonaws-personalize

![amazonaws-personalize Banner](banner.svg)

[![npm version](https://img.shields.io/npm/v/@n8n-dev/n8n-nodes-amazonaws-personalize.svg)](https://www.npmjs.com/package/@n8n-dev/n8n-nodes-amazonaws-personalize)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

**Stop writing amazonaws-personalize API integrations by hand.**

Every time you connect n8n to amazonaws-personalize, you waste hours mapping endpoints, defining parameters, and debugging schemas. You copy-paste from docs, fix edge cases, and pray nothing breaks.

**What if connecting n8n to amazonaws-personalize took 5 minutes, not half a day?**

This node gives you **1+ resources** out of the box: **Default**: with full CRUD operations, typed parameters, and zero manual configuration.

---

## What You Get

- **Zero boilerplate**: Resources, operations, and fields are pre-configured and ready to use
- **Full CRUD**: Create, read, update, and delete support where the API allows it
- **Typed parameters**: No more guessing field types
- **Built-in auth**: API key authentication, ready to go
- **Declarative**: Native n8n performance, no custom execute() overhead

---

## Install

```bash
npm install @n8n-dev/n8n-nodes-amazonaws-personalize
```

**Or in n8n:**
1. **Settings → Community Nodes → Install**
2. Search: `@n8n-dev/n8n-nodes-amazonaws-personalize`
3. Click **Install**

---

## Quick Start

1. Install the node (above)
2. Add credentials: **amazonaws-personalize API** → paste your API key
3. Drag the **amazonaws-personalize** node into your workflow
4. Pick a resource → pick an operation → done.

That's it. No configuration files. No code. It just works.

---

## Resources

<details>
<summary><b>Default</b> (66 operations)</summary>

- Post Create Batch Inference Job
- Post Create Batch Segment Job
- Post Create Campaign
- Post Create Dataset
- Post Create Dataset Export Job
- Post Create Dataset Group
- Post Create Dataset Import Job
- Post Create Event Tracker
- Post Create Filter
- Post Create Metric Attribution
- Post Create Recommender
- Post Create Schema
- Post Create Solution
- Post Create Solution Version
- Post Delete Campaign
- Post Delete Dataset
- Post Delete Dataset Group
- Post Delete Event Tracker
- Post Delete Filter
- Post Delete Metric Attribution
- Post Delete Recommender
- Post Delete Schema
- Post Delete Solution
- Post Describe Algorithm
- Post Describe Batch Inference Job
- Post Describe Batch Segment Job
- Post Describe Campaign
- Post Describe Dataset
- Post Describe Dataset Export Job
- Post Describe Dataset Group
- Post Describe Dataset Import Job
- Post Describe Event Tracker
- Post Describe Feature Transformation
- Post Describe Filter
- Post Describe Metric Attribution
- Post Describe Recipe
- Post Describe Recommender
- Post Describe Schema
- Post Describe Solution
- Post Describe Solution Version
- Post Get Solution Metrics
- Post List Batch Inference Jobs
- Post List Batch Segment Jobs
- Post List Campaigns
- Post List Dataset Export Jobs
- Post List Dataset Groups
- Post List Dataset Import Jobs
- Post List Datasets
- Post List Event Trackers
- Post List Filters
- Post List Metric Attribution Metrics
- Post List Metric Attributions
- Post List Recipes
- Post List Recommenders
- Post List Schemas
- Post List Solution Versions
- Post List Solutions
- Post List Tags For Resource
- Post Start Recommender
- Post Stop Recommender
- Post Stop Solution Version Creation
- Post Tag Resource
- Post Untag Resource
- Post Update Campaign
- Post Update Metric Attribution
- Post Update Recommender

</details>

---

## Why This Node?

**Without this node:**
- Hours of manual API integration
- Copy-pasting from amazonaws-personalize docs
- Debugging auth, pagination, error handling
- Maintaining your own client code

**With this node:**
- Install → configure → use. 5 minutes.
- Auto-generated from the official amazonaws-personalize OpenAPI spec
- Always up to date when the API changes
- Native n8n performance

---

## Auto-Generated
This node was auto-generated from the official **amazonaws-personalize** OpenAPI specification using
[@n8n-dev/n8n-openapi-node-ultimate](https://github.com/kelvinzer0/n8n-openapi-node-ultimate),
then validated against the live API so you get accurate types and real parameters, not guesswork.

When the amazonaws-personalize API updates, this node updates too.

---

## Support This Project

If this node saved you hours of work, consider supporting continued development, new APIs, better error handling, and faster updates.

[![Keep It Moving.](https://crypto-donate.insidexofficial.workers.dev/eyJ0aXRsZSI6IktlZXAgSXQgTW92aW5nIiwiZGVzYyI6Ik9uZSBkZXZlbG9wZXIgYnVpbHQgYSB0b29sIHRoYXQgYXV0by1nZW5lcmF0ZXNcbm44biBub2RlcyBmcm9tIGFueSBPcGVuQVBJIHNwZWMuXG5cbllvdXIgZG9uYXRpb24gZnVuZHMgbmV3IGZlYXR1cmVzLCBtb3JlIEFQSSBzdXBwb3J0LFxuYW5kIGJldHRlciB0b29saW5nIGZvciBldmVyeSBkZXZlbG9wZXIgYWZ0ZXIgeW91LiIsInRhcmdldCI6NTAwMCwiYWRkcmVzc2VzIjp7ImV0aGVyZXVtIjoiMHhmMDU1NWQ0MGRiRkI0ZTNCZjA3MDQ0MjgyQjc4RjJmRTFmNTFFZjcyIiwic29sYW5hIjoiNlpEVk5BYmpZZExEcXo4cGt3VUNHYllaNVV3QlFranB0QzU1Wk5vTFcybVUifSwiZGlzY29yZCI6Imh0dHBzOi8vZGlzY29yZC5nZy9wdERaOGU0aDkzIn0/badge)](https://n8n-code.github.io/membership/#/eyJ0aXRsZSI6IktlZXAgSXQgTW92aW5nIiwiZGVzYyI6Ik9uZSBkZXZlbG9wZXIgYnVpbHQgYSB0b29sIHRoYXQgYXV0by1nZW5lcmF0ZXNcbm44biBub2RlcyBmcm9tIGFueSBPcGVuQVBJIHNwZWMuXG5cbllvdXIgZG9uYXRpb24gZnVuZHMgbmV3IGZlYXR1cmVzLCBtb3JlIEFQSSBzdXBwb3J0LFxuYW5kIGJldHRlciB0b29saW5nIGZvciBldmVyeSBkZXZlbG9wZXIgYWZ0ZXIgeW91LiIsInRhcmdldCI6NTAwMCwiYWRkcmVzc2VzIjp7ImV0aGVyZXVtIjoiMHhmMDU1NWQ0MGRiRkI0ZTNCZjA3MDQ0MjgyQjc4RjJmRTFmNTFFZjcyIiwic29sYW5hIjoiNlpEVk5BYmpZZExEcXo4cGt3VUNHYllaNVV3QlFranB0QzU1Wk5vTFcybVUifSwiZGlzY29yZCI6Imh0dHBzOi8vZGlzY29yZC5nZy9wdERaOGU0aDkzIn0)

---

## License

MIT © [kelvinzer0](https://github.com/n8n-code)
