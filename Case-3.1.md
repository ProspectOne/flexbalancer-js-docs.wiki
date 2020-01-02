## Case 3.1: Geolocation with excluded country <a name="case3.1"></a>

The Case: User has different providers for 2 regions - using 1 CDN for the USA and another CDN for the rest of the world.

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
            cname: 'www.bar.com',
            iso: 'US'
        }
    ],
    defaultProvider: 'jsdelivr-cdn', // Use If no country match
    defaultTtl: 20 // The DNS TTL to be applied to DNS responses in seconds.
};


function onRequest(req: IRequest, res: IResponse) {
    const { providers, defaultProvider, defaultTtl } = configuration;

    let defaultCandidate = providers.filter(
        (provider) => provider.name == defaultProvider
    );

    if (!req.location.country) {
        res.setAddr(defaultCandidate[0].cname);
        res.setTTL(defaultTtl);
    return;
    }

    let candidate = providers.filter(
        (provider) => provider.iso == req.location.country 
    );

    if (!candidate.length) {
        res.setAddr(defaultCandidate[0].cname)
    } else {
        res.setAddr(candidate[0].cname);
    }

    res.setTTL(defaultTtl);
    return;
}
```