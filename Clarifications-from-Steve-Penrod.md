### 1. POST /login
```
• What HTTP header should be used on subsequent requests after login success? i.e. Authorization: Bearer?
• What username / password is this referring to? (e.g. Safepaths App, HA username /pass)
• Is the HA going to store the Google Maps Key on this endpoint? ie. not hardcoded to client
```


The /login was intended to be how the user of the particular web tool authenticated with whatever backend system is in place -- i.e. if there were already credentials it might be a passthru of sorts. Subsequent authenticated calls would need to use the token obtained from there. If you look at the doLogin() method you see we store the token returned in localStorage and set a cookie with it.

### 2. POST /redacted_trail
```
• What is identifier ? Does it identify the trail ?
• What is organization_id used for?
• Can multiple organizations be used on the same server?
• If so, Is this endpoint used to update an existing entry?
• To follow CRUD conventions should we implement a POST /redacted_trail for new entries and UPDATE /redacted_trail for updates?
```

The identifier is just some unique ID for the interviewed patient. We were using the name of the loaded JSON file as that identifier. 

### 3. GET /redacted_trails
```
• Our understanding is that Auth token sent on this request identifies the username sent in /login which in turn corresponds to user_id. Is this correct?
```

The organization_id allows the system to support multiple organizations, assuming the user/pass got them logged in to that org.  Many HA will only have the one organization that they represent, but we built it so that you could have a server that provided support for multiple HAs -- they'd just need unique usernames. 

Having an update and delete probably makes sense, for our original implementation we just overwrote it.
redacted_trails will likely be used by a totally different user.  This is the head of the HA back at the main office pulling in all of the redacted reports from all of the individual contact tracers out in the field.


### 4. POST /safe_paths
```
• Not confusing, but don't really understand why we would be returning data almost identical to payload
```

I'm guessing at some point the contact_points that get posted will potentially be further redacted by the head of the HA within the Publisher.  They already have the ability to reduce the data based on the time window, plus it removes duplicated data (although that would never really happen, ideally).


### 5. safe-paths.json
```
• Similar to previous questions. What is organization_id?
• Shouldn't the request be made for all safe-paths rather than on organization_id?
```

As mentioned above, the organization_id might be meaningless for most single-org HAs.