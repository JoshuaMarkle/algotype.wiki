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

Each user has a unique email (their **base email**). Users then have the option to link other forms of auth like a password/provider.

## Sign Up

```
function signupWithEmail(email, password):
  if userExists(email):
    return error("Account already exists with this email")
  createUser(email=email, password=password, providers=[])
  return success("Signed up and logged in")
```

```
function signupWithProvider(provider):
  providerEmail = getProviderEmail(provider)
  
  if userExists(providerEmail):
    linkProviderToUser(userWithEmail(providerEmail), provider)
    return success("Linked and logged in")
  
  createUser(email=providerEmail, password=null, providers=[provider])
  return success("Signed up and logged in")
```

## Login

```
function loginWithEmail(email, password):
  if !userExists(email):
    return error("No account found")
  if !verifyPassword(email, password):
    return error("Invalid credentials")
  return success("Logged in")
```

```
function loginWithProvider(provider):
  providerEmail = getProviderEmail(provider)
  
  if userExists(providerEmail):
    if providerLinkedToUser(provider, userWithEmail(providerEmail)):
      return success("Logged in")
    else:
      linkProviderToUser(userWithEmail(providerEmail), provider)
      return success("Provider linked and logged in")
  
  createUser(email=providerEmail, password=null, providers=[provider])
  return success("New user created and logged in")
```

## Linking Providers

```
function linkProvider(currentUser, provider):
  providerEmail = getProviderEmail(provider)

  if providerAlreadyLinked(provider):
    return error("Provider already linked to another account")

  addProviderToUser(currentUser, provider)
  return success("Provider linked")
```

## Remove Provider/Password

```
function unlinkProvider(currentUser, provider):
  if onlyLoginMethod(currentUser, provider):
    return error("Cannot remove the only login method")
  removeProviderFromUser(currentUser, provider)
  return success("Provider unlinked")
```

```
function removePassword(currentUser):
  if onlyLoginMethod(currentUser, password):
    return error("Cannot remove the only login method")
  removePasswordFromUser(currentUser)
  return success("Password removed")
```

## Account Recovery

In the case that the user forgets their password or needs to sign in with their account without a password, there will be the option for magic link login where the user is sent an email and then they receive a link to login.