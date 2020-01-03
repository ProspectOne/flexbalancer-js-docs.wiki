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
    defaultTtl: 20, // The DNS TTL to be applied to DNS responses in seconds.
    fallBack: 'www.baz.com'
};

function onRequest(req: IRequest, res: IResponse) {
    const { providers, defaultProvider, defaultTtl,fallBack } = configuration;

    // Select default candidate from providers list
    let defaultCandidate = providers.find(
        (provider) => provider.name == defaultProvider
    );

    // Set default answer
    let defaultAnswer = (defaultCandidate) ? defaultCandidate.cname : fallBack;
    res.setAddr(defaultAnswer);
    res.setTTL(defaultTtl);

    // Check if user country is determined and has corresponding provider
    if (req.location.country) {
        let candidate = providers.find(
            (provider) => provider.iso == req.location.country 
        );

        if (candidate) {
            res.setAddr(candidate.cname);
        }
    }
    return;
}
```