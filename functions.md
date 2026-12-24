## Functions
1. Get all subpages of AINB
> Re-use `get_subpages()` from https://github.com/DVRTed/enwiki-bots/blob/master/index.js#L31 that handles /AINB, archives and backlog bonanza (thanks, Kowal)
2. Batch query revisions of those pages (bump this after flag)
3. Perform "Checks" 
4. Login
5. Write to "User:DVRTed bot/AINB format errors" or "Wikipedia:AI noticeboard/AINB/Errors"

# Overall output
```
==Errors in AINB reports===
<output from Checks and output>
```

## Checks and output
1. Case banner

    a. Assert there is exactly one {{AINB case banner}}
    
    b. Assert the banner doesn't have params other than these: 
    > `cleanup, llmprod, conduct, case_name, original_file_date, case_type, note, topic`

    c. Assert these required params exist and aren't blank: `cleanup`, `llmprod`, `conduct`

    d. Assert `cleanup`, `llmprod`, `conduct`, `case_type`, `case_name` has supported values, which are
```
cleanup = analysis, ongoing, completed, unnecessary

llmprod = undetermined, waiting, ongoing, completed, unnecessary

conduct = review, admin, hold, inactive, pblock, siteblock, resolved

case_type = article, user, group

case_name = WP:AINB/XYZ

original_file_date = 26 October 2026 format (yuck) for consistency w/ the preload
```

* Output
```html
===Missing or duplicated banner===
# [[Wikipedia:AI noticeboard/JonDoe]]
# [[Wikipedia:AI noticeboard/JonDough]]

===Banner with unknown parameters===
# [[Wikipedia:AI noticeboard/JonDoe]]: unrecognized <code>unknown_param1</code>, ...

===Banner with missing required parameters===
# [[Wikipedia:AI noticeboard/JonDoe]]: missing <code>missing_param</code>, ...

===Banner with unknown parameter values===
# [[Wikipedia:AI noticeboard/JonDoe]]: unknown <code>unknown_value1</code> in <code>param1</code>, ...
```
2. 