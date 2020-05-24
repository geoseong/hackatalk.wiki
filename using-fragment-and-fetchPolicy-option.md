
- [Enhancing Reusability with Fragments: More GraphQL Concepts
](https://www.howtographql.com/advanced/2-more-graphql-concepts/)

## Using Fragment
- [Using fragments to share code: Apollo client tutorial](https://www.apollographql.com/docs/tutorial/queries/#using-fragments-to-share-code)
> You may have noticed that the queries for fetching a list of launches and fetching a launch detail share a lot of the same fields. When we have two GraphQL operations that contain the same fields, we can use a fragment to share fields between the two.

### definition
```
/* launch.tsx */
export const LAUNCH_TILE_DATA = gql`
  fragment LaunchTile on Launch {
    id
    isBooked
    rocket {
      id
      name
    }
    mission {
      name
      missionPatch
    }
  }
`;
```
### using fragment in query
```
/* otherpage.tsx */
import { LAUNCH_TILE_DATA } from './launches';

const GET_LAUNCHES = gql`
  query launchList($after: String) {
    launches(after: $after) {
      cursor
      hasMore
      launches {
        ...LaunchTile
      }
    }
  }
  ${LAUNCH_TILE_DATA}
`;
```

## Fetch Policy
- [Customizing the fetch policy: Apollo client Tutorial](https://www.apollographql.com/docs/tutorial/queries/#customizing-the-fetch-policy)