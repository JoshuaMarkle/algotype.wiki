# Database Tables

## Challenges Table

This `challenges` table has all of the problems that [algotype.net](https://algotype.net).

| Column | Type |
| --- | --- |
| ID | uuid |
| slug | text |
| title | text |
| description | text |
| language | text |
| lines | int2 |
| source | text |
| mode | text |
| tokens | jsonb |

- slug: unique name for the problem (used for dynamic links)
- tokens: large amount of jsonb formatted a certain way for the realtime typing tests

## History

The `history` table contains all of the tests taken on the site.

| Column | Type |
| --- | --- |
| ID | uuid |
| user_id | uuid |
| wpm | int2 |
| acc | float4 |
| time | int2 |
| language | text |
| mode | text |
| slug | text |
| created_at | timestamptz |

- Only authenticated users can only access this table and only the entries that match their `user_id`.

# Authentication

Each user has a unique id and email. Users have the option to make an account by:
- Email + password pair
- GitHub account
- Google account

## Email/Provider Conflicts

In case there is an email conflict, the email + password pair takes precedence and the Github and Google accounts both link to the base email.

## Additional Info

For each user, additional info is keep such as the amount of tests started and tests completed.