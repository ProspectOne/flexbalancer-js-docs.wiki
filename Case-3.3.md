## Case 3.3 Pick the best performance provider for user country <a name="case3.3"></a>

The Case. In fact, this is one of the most popular cases: select the CDN with the best performance for user's country. It is very useful and not complicated at all.

First goes our `configuration`:
```typescript
const configuration = {
    /** List of  providers configuration*/
    providers: [
        {
            name: ('akamai' as TCDNProvider), // CDN Provider alias to work with
            cname: 'my-akamai.origin.cdn.com' // cname to pick as a result
        },
        {
            name: ('cloudflare' as TCDNProvider),
            cname: 'my-cloudflare.origin.cdn.com' // cname to pick as a result
        },
        {
            name: ('aws-cloudfront' as TCDNProvider),
            cname: 'my-cloudfront.origin.cdn.com' // cname to pick as a result
        },
        {
            name: ('verizon-edgecast-cdn' as TCDNProvider),
            cname: 'my-edgecast.origin.cdn.com' // cname to pick as a result
        },
        {
            name: ('g-core-labs' as TCDNProvider),
            cname: 'my-gcore.origin.cdn.com' // cname to pick as a result
        }
    ],
    defaultTtl: 10 // The DNS TTL to be applied to DNS responses in seconds.
};
```
We simply list our providers candidates, their [TCDNProvider-type](Custom-Answers-API#tcdnprovider) names and the desired answers.

Then, we define our functions, we need those to determine the lowest array index and the lowest property (it will be `performance`, remember, [The lower value - the better performance.](https://www.cdnperf.com/))
```typescript
/**
 * Returns index of lowest number in array
 */
const getLowest = (array: number[]): number => array.indexOf(Math.min(...array));
/**
 * Picks item with lowest value in property
 */
const getLowestByProperty = <T>(array: T[], property):T => array[getLowest(array.map(item => item[property]))];
```