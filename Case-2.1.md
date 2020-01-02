## Case 2.1: Balancing based on the CDN with the better Performance <a name="case2.1"></a>

The Case: A customer uses 2+ CDN providers. Their user is simply balanced to the better performing one.

We will use [fetchCdnRumPerformance](Custom-Answers-API#fetchcdnrumperformance) function provided by PerfOps that gets CDN Performance for the last hour. For the Performance, the lower result - the better (means the better query speed, see the  statistics at [CDNPerf](https://www.cdnperf.com/)).    

First of all let's prepare out `configuration`, let's make it simple, with only two providers:
```typescript
const configuration = {
    /** List of  providers configuration*/
    providers: [
        {
            name: ('jsdelivr-cdn' as TCDNProvider), // CDN Provider alias to work with
            cname: 'www.foo.com' // cname to pick as a result
        },
        {
            name: ('cloudflare' as TCDNProvider),
            cname: 'www.bar.com'
        }
    ],
    defaultTtl: 20 // The DNS TTL to be applied to DNS responses in seconds.
};
```