This document outlines the target goals & capabilities for this analytics package as well as technical details and suggestions.

## Tech stack

* AWS Pinpoint
  * Kinesis Data Firehose
  * Elasticsearch
  * S3 backup

## Goals

This module seeks to provide standard analytics tracking and the ability to programmatically optimise a WordPress site (content, interface elements, anything) via multivariate testing.

## Requirements

* basic event tracking out of the box eg. page views, time on page, scroll depth, clicks & form submissions
* API endpoints for querying analytics data
* multivariate testing tools
  * register tests programmatically
  * deliver the winning variation after tests end
  * test against segment
  * test against percentage of visitors
  * set end criteria eg. date or number of impressions
  * set conversion goal (eg. click)
  * data querying convenience methods eg. get_conversions, get_insights

### Multivariate tests

Programmatically created multivariate tests could result in a huge number of tests and results to track. An example is tracking alternatives to an article title. A busy publication may produce 20 articles per day, after 2 weeks that would amount to 280 different tests.

#### Technical constraints

* need to shard audiences by percentage, detailed segment, exclusions
* support for page caching, crucial for scalability and performance
* cookies are limited to 4096 bytes in most browsers so could track maybe ~400 tests per user at best
* conversion goal is tracked client side, but configured server side
* programmatic variations need to be handled server side
* need to query analytics data for variation conversions per test
* need client side / API data for tests & winners

#### Conversions

A completed activity either online or offline that meets with your business goals.

* click
* scroll %
* scrolls into view
* time on page
* ...

They have a type, and a value. For example `click` + `css selector`, or `scroll` + `percentage value` etc...

* method to retrieve the `data-` attributes for tracking element specific event?
* output `<span>` with data attributes around variant handler output?
* use slow JS queries to scan page for variant instances?
* time on page & scroll % need no specific HTML
* what if it's lower level, eg. configuration data being tested? Custom test? Datalayer check?

We could track everything or a lot, provides historical data then. This is how some analytics providers do it.

#### Audiences & sharding

How do we determine who should be part of a test?

* Random probability - useful for testing on a percentage of entire traffic
* Segments - logged in, on mobile, in the US
* Exclusions - already part of a test? Logged in? On mobile?

Should a user who is already part of a test be allowed to be part of another test? 

* Multiple tests running together could have side effects on each other
* Traffic is finite, if 33% are part of one test only two other tests could run at the same time

### User interface

This is a low-level tool but should provide some guidance on UI implementations, analysing data and reporting insights.