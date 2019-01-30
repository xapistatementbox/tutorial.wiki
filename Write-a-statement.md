As a xAPI statement is a JSON object sent to the Learning Record Store (LRS), there are many options to write a statement. 

# xAPI Lab Form

1. Go to https://adlnet.github.io/xapi-lab/.
2. Fill out the form
3. Get the statement from the Statement Editor box.

```json
{
    "actor": {
        "mbox": "mailto:guest@URL.url",
        "objectType": "Agent"
    },
    "verb": {
        "id": "http://adlnet.gov/expapi/verbs/launched",
        "display": {
            "en-US": "launched"
        }
    },
    "object": {
        "id": "http://adlnet.gov/expapi/activities/example",
        "definition": {
            "name": {
                "en-US": "Example Activity"
            },
            "description": {
                "en-US": "Example activity description"
            },
            "type": "https://xapistatementbox.github.io"
        },
        "objectType": "Activity"
    }
}
```


# Editor

1. Open a text editor.
2. Write the statement from scratch as JSON.

# Code (xAPI Wrapper/JavaScript)

1. Create a HTML page.
2. Download script from https://github.com/adlnet/xAPIWrapper and embed.

```javascript
<script type="text/javascript" src="js/xapiwrapper.min.js"></script>
```

3. Add JavaScript to create statement.

```javascript
    //define the xapi statement being sent from scratch
    var statement = new ADL.XAPIStatement(
    new ADL.XAPIStatement.Agent(ADL.XAPIWrapper.hash('mailto:guest@[DOMAIN]'), 'Guest'),
    new ADL.XAPIStatement.Verb('http://adlnet.gov/expapi/verbs/launched', 'launched'),
    new ADL.XAPIStatement.Activity('https://[URLID]', 'Demo')
    );
```

4.  Get string from the JSON object.

    `JSON.stringify(statement, null, 4)`

The above example writes this statement:

    {
    "actor": {
        "objectType": "Agent",
        "name": "Guest",
        "mbox_sha1sum": "eebc17aa5e5dbf9a5a291d47063c6d296f3ebd62"
    },
    "verb": {
        "id": "http://adlnet.gov/expapi/verbs/launched",
        "display": {
            "en-US": "launched"
        }
    },
    "object": {
        "objectType": "Activity",
        "id": "https://xapi.xlearnlab.com/demos/statementcreate.html",
        "definition": {
            "name": {
                "en-US": "Demo"
            }
        }
    }
    }



