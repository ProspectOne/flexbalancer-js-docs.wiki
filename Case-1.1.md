## Case 1.1: Provider Availability with Weights. <a name="case1.1"></a>

The Case: A customer uses 2+ CDN providers. A user is directed to the CDN that is available at a given point in time. If both CDNs are available the decision is based on weight.

Let's create our `configuration` object. We should have 'cname' (answer), 'name' (CDN alias) and 'weight' properties:
```typescript
const configuration = {
    /** List of  providers configuration*/
    providers: [
        {
            name: ('jsdelivr-cdn' as TCDNProvider), // CDN Provider alias to work with
            cname: 'www.foo.com', // cname to pick as a result
            weight: 50 // 
        },
        {
            name: ('cloudflare' as TCDNProvider),
            cname: 'www.bar.com',
            weight: 30
        }
    ],
    defaultTtl: 20 // The DNS TTL to be applied to DNS responses in seconds.
};
```
We have only two providers but there can be as many as you need.

We will also need to define functions that will allow us to select the highest availability or weight values:
```typescript
/**
 * Returns index of highest number in array
 */
const getHighest = (array: number[]): number => array.indexOf(Math.max(...array));
/**
 * Picks item which highest value in property
 */
const getHighestByProperty = <T>(array: T[], property):T => array[getHighest(array.map(item => item[property]))];
/**
 * Returns true if all elements have the same value
 */
const areEqual = (array: number[]): boolean => array.every( v => v === array[0] );
/**
 * Returns true if all property values are equal 
 */
const allEqualByProperty = <T>(array: T[], property):boolean => areEqual(array.map(item => item[property]));
```
Now, we should create our 'main' onRequest function, parse our configuration and get uptime values:
```typescript
    const { providers, defaultTtl } = configuration;

    // get Providers uptimes
    const uptimeProvidersData = providers.map(
        (provider) => ({
            provider,
            uptime: fetchCdnRumUptime(provider.name)
        })
    );
```
Then we check provider uptimes and if those are not equal - set answer to `cname` associated with the best available (highest uptime) provider and return that data & finish script:
```typescript
    // Check if CDN uptime values are equal 
    let equal = allEqualByProperty(uptimeProvidersData, 'uptime');

    if(equal !== true) { // if not-return cname for provider with the best uptime
        res.setAddr(getHighestByProperty(uptimeProvidersData, 'uptime').provider.cname);
        res.setTTL(defaultTtl);
        return;
    }
```
Well in that rare case when all providers have equal uptimes - let's pick the one with the highest weight and return its `cname`:
```typescript
    // Uptimes are equal, return cname of the provider with highest weight
    res.setAddr(getHighestByProperty(providers, 'weight').cname);
    res.setTTL(defaultTtl);
    return;
```
Here we go!

The full code of our script is here:
```typescript
const configuration = {
    /** List of  providers configuration*/
    providers: [
        {
            name: ('jsdelivr-cdn' as TCDNProvider), // CDN Provider alias to work with
            cname: 'www.foo.com', // cname to pick as a result
            weight: 50 // 
        },
        {
            name: ('cloudflare' as TCDNProvider),
            cname: 'www.bar.com',
            weight: 30
        }
    ],
    defaultTtl: 20 // The DNS TTL to be applied to DNS responses in seconds.
};
/**
 * Returns index of highest number in array
 */
const getHighest = (array: number[]): number => array.indexOf(Math.max(...array));
/**
 * Picks item which highest value in property
 */
const getHighestByProperty = <T>(array: T[], property):T => array[getHighest(array.map(item => item[property]))];
/**
 * Returns true if all elements have the same value
 */
const areEqual = (array: number[]): boolean => array.every( v => v === array[0] );
/**
 * Returns true if all property values are equal 
 */
const allEqualByProperty = <T>(array: T[], property):boolean => areEqual(array.map(item => item[property]));


function onRequest(req: IRequest, res: IResponse) {
    const { providers, defaultTtl } = configuration;

    // get Providers uptimes
    const uptimeProvidersData = providers.map(
        (provider) => ({
            provider,
            uptime: fetchCdnRumUptime(provider.name)
        })
    );

    // Check if CDN uptime values are equal 
    let equal = allEqualByProperty(uptimeProvidersData, 'uptime');

    if(equal !== true) { // if not-return cname for provider with the best uptime
        res.setAddr(getHighestByProperty(uptimeProvidersData, 'uptime').provider.cname);
        res.setTTL(defaultTtl);
        return;
    }

    // Uptimes are equal, return cname of the provider with highest weight
    res.setAddr(getHighestByProperty(providers, 'weight').cname);
    res.setTTL(defaultTtl);
    return;
}
```