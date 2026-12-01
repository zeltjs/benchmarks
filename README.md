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
* __Node:__ `v24.23.0`
* __Run:__ Tue Dec 01 2026 15:37:05 GMT+0000 (Coordinated Universal Time)
* __Method:__ `autocannon -c 100 -d 40 -p 10 localhost:3000` (two rounds; one to warm-up, one to measure)

|                          | Version  | Router | Requests/s | Latency (ms) | Throughput/Mb |
| :--                      | --:      | --:    | :-:        | --:          | --:           |
| 0http                    | 4.4.0    | ✓      | 90075.2    | 10.59        | 16.06         |
| restana                  | v5.2.0   | ✓      | 88980.8    | 10.74        | 15.87         |
| node-http                | v24.23.0 | ✗      | 86619.2    | 10.95        | 15.45         |
| polka                    | 0.5.2    | ✓      | 85294.4    | 11.14        | 15.21         |
| connect                  | 3.7.0    | ✗      | 83811.2    | 11.37        | 14.95         |
| h3                       | 1.15.11  | ✗      | 82600.0    | 11.62        | 14.73         |
| fastify                  | 5.12.8   | ✓      | 81796.8    | 11.70        | 14.67         |
| h3-router                | 1.15.11  | ✓      | 80704.0    | 11.87        | 14.39         |
| connect-router           | 2.3.0    | ✓      | 78232.0    | 12.30        | 13.95         |
| micro                    | 10.0.2   | ✗      | 77390.4    | 12.44        | 13.80         |
| hono                     | 4.13.23  | ✓      | 73389.2    | 13.08        | 12.04         |
| nestjs-fastify           | 10.4.22  | ✓      | 65293.2    | 14.76        | 11.71         |
| koa                      | 3.3.0    | ✗      | 63088.0    | 15.42        | 11.25         |
| adonisjs                 | 7.8.1    | ✓      | 58958.4    | 16.47        | 10.52         |
| koa-router               | 15.7.1   | ✓      | 58080.0    | 16.78        | 10.36         |
| express                  | 5.3.0    | ✓      | 56259.2    | 17.31        | 10.03         |
| zeltjs                   | 0.5.0    | ✓      | 55787.2    | 17.43        | 9.15          |
| hapi                     | 21.4.14  | ✓      | 52048.8    | 18.78        | 9.28          |
| microrouter              | 3.1.3    | ✓      | 49952.8    | 19.57        | 8.91          |
| srvx                     | 0.11.22  | ✗      | 49820.0    | 19.56        | 9.69          |
| express-with-middlewares | 5.3.0    | ✓      | 45497.6    | 21.46        | 16.92         |
| nestjs-express           | 10.4.22  | ✓      | 36317.4    | 27.04        | 8.73          |
| fastify-big-json         | 5.12.8   | ✓      | 19608.8    | 50.48        | 225.62        |
| trpc-router              | 11.35.1  | ✓      | 16718.9    | 59.30        | 3.81          |
| restify                  | 11.1.0   | ✓      | N/A        | N/A          | N/A           |
| whatwg-node-server       | 0.10.18  | ✗      | N/A        | N/A          | N/A           |
