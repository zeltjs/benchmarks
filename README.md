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
* __Node:__ `v24.22.2`
* __Run:__ Sun Nov 01 2026 05:40:56 GMT+0000 (Coordinated Universal Time)
* __Method:__ `autocannon -c 100 -d 40 -p 10 localhost:3000` (two rounds; one to warm-up, one to measure)

|                          | Version  | Router | Requests/s | Latency (ms) | Throughput/Mb |
| :--                      | --:      | --:    | :-:        | --:          | --:           |
| 0http                    | 4.4.0    | ✓      | 59773.6    | 16.24        | 10.66         |
| restana                  | v5.2.0   | ✓      | 58612.8    | 16.57        | 10.45         |
| h3-router                | 1.15.11  | ✓      | 54091.2    | 17.98        | 9.65          |
| fastify                  | 5.12.7   | ✓      | 53407.2    | 18.23        | 9.58          |
| node-http                | v24.22.2 | ✗      | 53091.2    | 18.35        | 9.47          |
| connect                  | 3.7.0    | ✗      | 52548.0    | 18.54        | 9.37          |
| polka                    | 0.5.2    | ✓      | 52079.2    | 18.71        | 9.29          |
| h3                       | 1.15.11  | ✗      | 51423.4    | 18.95        | 9.17          |
| micro                    | 10.0.1   | ✗      | 48547.2    | 20.10        | 8.66          |
| connect-router           | 2.2.0    | ✓      | 47741.6    | 20.46        | 8.51          |
| hono                     | 4.13.16  | ✓      | 44748.0    | 21.85        | 7.34          |
| nestjs-fastify           | 10.4.22  | ✓      | 40900.6    | 23.96        | 7.33          |
| koa                      | 3.2.1    | ✗      | 38763.0    | 25.30        | 6.91          |
| adonisjs                 | 7.8.1    | ✓      | 38635.8    | 25.38        | 6.89          |
| zeltjs                   | 0.5.0    | ✓      | 38517.6    | 25.46        | 6.32          |
| koa-router               | 15.7.1   | ✓      | 34964.2    | 28.09        | 6.24          |
| express                  | 5.3.0    | ✓      | 33166.4    | 29.65        | 5.91          |
| hapi                     | 21.4.12  | ✓      | 32517.6    | 30.25        | 5.80          |
| srvx                     | 0.11.22  | ✗      | 31198.0    | 31.54        | 6.07          |
| microrouter              | 3.1.3    | ✓      | 28787.2    | 34.23        | 5.13          |
| express-with-middlewares | 5.3.0    | ✓      | 27143.6    | 36.33        | 10.10         |
| nestjs-express           | 10.4.22  | ✓      | 22209.2    | 44.51        | 5.34          |
| fastify-big-json         | 5.12.7   | ✓      | 14599.8    | 67.96        | 167.97        |
| trpc-router              | 11.22.1  | ✓      | 11688.8    | 84.99        | 2.66          |
| restify                  | 11.1.0   | ✓      | N/A        | N/A          | N/A           |
| whatwg-node-server       | 0.10.18  | ✗      | N/A        | N/A          | N/A           |
