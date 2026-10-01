<div align="center"> <a href="https://fastify.dev/">
    <img
      src="https://github.com/fastify/graphics/raw/HEAD/fastify-landscape-outlined.svg"
      width="650"
      height="auto"
    />
  </a>
</div>

<div align="center">

[![CI](https://github.com/fastify/fastify/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/fastify/fastify/actions/workflows/ci.yml)
[![Package Manager
CI](https://github.com/fastify/fastify/actions/workflows/package-manager-ci.yml/badge.svg?branch=main)](https://github.com/fastify/fastify/actions/workflows/package-manager-ci.yml)
[![Web
site](https://github.com/fastify/fastify/actions/workflows/website.yml/badge.svg?branch=main)](https://github.com/fastify/fastify/actions/workflows/website.yml)
[![neostandard javascript style](https://img.shields.io/badge/code_style-neostandard-brightgreen?style=flat)](https://github.com/neostandard/neostandard)
[![CII Best Practices](https://bestpractices.coreinfrastructure.org/projects/7585/badge)](https://bestpractices.coreinfrastructure.org/projects/7585)

</div>

<div align="center">

[![NPM
version](https://img.shields.io/npm/v/fastify.svg?style=flat)](https://www.npmjs.com/package/fastify)
[![NPM
downloads](https://img.shields.io/npm/dm/fastify.svg?style=flat)](https://www.npmjs.com/package/fastify)
[![Security Responsible
Disclosure](https://img.shields.io/badge/Security-Responsible%20Disclosure-yellow.svg)](https://github.com/fastify/fastify/blob/main/SECURITY.md)
[![Discord](https://img.shields.io/discord/725613461949906985)](https://discord.gg/fastify)
[![Contribute with Gitpod](https://img.shields.io/badge/Contribute%20with-Gitpod-908a85?logo=gitpod&color=blue)](https://gitpod.io/#https://github.com/fastify/fastify)
![Open Collective backers and sponsors](https://img.shields.io/opencollective/all/fastify)

</div>

<br />

# TL;DR

* [Fastify](https://github.com/fastify/fastify) is a fast and low overhead web framework for Node.js.
* This package shows how fast it is compared to other JS frameworks: these benchmarks do not pretend to represent a real-world scenario, but they give a **good indication of the framework overhead**.
* The benchmarks are run automatically on GitHub actions, which means they run on virtual hardware that can suffer from the "noisy neighbor" effect; this means that the results can vary.
* For metrics (cold-start) see [metrics.md](./METRICS.md)

# Requirements

To be included in this list, the framework should captivate users' interest. We have identified the following minimal requirements:
- **Ensure active usage**: a minimum of 500 downloads per week
- **Maintain an active repository** with at least one event (comment, issue, PR) in the last month
- The framework must use the **Node.js** HTTP module

# Usage

Clone this repo. Then

```
node ./benchmark [arguments (optional)]
```

#### Arguments

* `-h`: Help on how to use the tool.
* `bench`:  Benchmark one or more modules.
* `compare`: Get comparative data for your benchmarks.

> Create benchmark before comparing; `benchmark bench`

> You may also compare all test results, at once, in a single table; `benchmark compare -t`

> You can also extend the comparison table with percentage values based on fastest result; `benchmark compare -p`
# Benchmarks

* __Machine:__ linux x64 | 4 vCPUs | 15.6GB Mem
* __Node:__ `v24.21.0`
* __Run:__ Thu Oct 01 2026 05:31:53 GMT+0000 (Coordinated Universal Time)
* __Method:__ `autocannon -c 100 -d 40 -p 10 localhost:3000` (two rounds; one to warm-up, one to measure)

|                          | Version  | Router | Requests/s | Latency (ms) | Throughput/Mb |
| :--                      | --:      | --:    | :-:        | --:          | --:           |
| 0http                    | 4.4.0    | ✓      | 76928.0    | 12.53        | 13.72         |
| restana                  | v5.2.0   | ✓      | 76360.0    | 12.59        | 13.62         |
| fastify                  | 5.12.5   | ✓      | 75038.4    | 12.82        | 13.45         |
| h3                       | 1.15.11  | ✗      | 72248.0    | 13.34        | 12.89         |
| connect                  | 3.7.0    | ✗      | 69769.2    | 13.87        | 12.44         |
| h3-router                | 1.15.11  | ✓      | 69216.4    | 13.95        | 12.34         |
| node-http                | v24.21.0 | ✗      | 68774.8    | 14.04        | 12.27         |
| polka                    | 0.5.2    | ✓      | 67510.0    | 14.29        | 12.04         |
| micro                    | 10.0.1   | ✗      | 66446.4    | 14.56        | 11.85         |
| hono                     | 4.13.12  | ✓      | 60184.0    | 16.10        | 9.87          |
| connect-router           | 2.2.0    | ✓      | 59777.6    | 16.21        | 10.66         |
| nestjs-fastify           | 10.4.22  | ✓      | 58266.4    | 16.65        | 10.45         |
| koa                      | 3.2.1    | ✗      | 53681.6    | 18.11        | 9.57          |
| whatwg-node-server       | 0.10.18  | ✗      | 53245.6    | 18.31        | 9.50          |
| zeltjs                   | 0.5.0    | ✓      | 50870.4    | 19.15        | 8.34          |
| koa-router               | 15.7.0   | ✓      | 49167.2    | 19.82        | 8.77          |
| adonisjs                 | 7.8.1    | ✓      | 48223.2    | 20.25        | 8.60          |
| hapi                     | 21.4.10  | ✓      | 42407.2    | 23.08        | 7.56          |
| srvx                     | 0.11.22  | ✗      | 38072.8    | 25.77        | 7.41          |
| express                  | 5.2.1    | ✓      | 37851.2    | 25.91        | 6.75          |
| microrouter              | 3.1.3    | ✓      | 35228.2    | 27.87        | 6.28          |
| express-with-middlewares | 5.2.1    | ✓      | 31300.0    | 31.45        | 11.64         |
| nestjs-express           | 10.4.22  | ✓      | 28920.4    | 34.08        | 6.95          |
| fastify-big-json         | 5.12.5   | ✓      | 14973.4    | 66.24        | 172.28        |
| trpc-router              | 11.19.0  | ✓      | 11489.6    | 86.48        | 2.62          |
| restify                  | 11.1.0   | ✓      | N/A        | N/A          | N/A           |
