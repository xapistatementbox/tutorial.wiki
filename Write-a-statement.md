As a xAPI statement is a JSON object sent to the Learning Record Store (LRS), there are many options to write a statement. 

# xAPI Lab Form

1. Go to https://adlnet.github.io/xapi-lab/.
2. Fill out the form
3. Get the statement from the Statement Editor box.

# Editor

1. Open a text editor.
2. Write the statement from scratch as JSON.

# Code (xAPI Wrapper/JavaScript)

1. Create a HTML page.
2. Download script from https://github.com/adlnet/xAPIWrapper and embed.

   `<script type="text/javascript" src="js/xapiwrapper.min.js"></script>`

3. Add JavaScript to create statement.

   `/define the xapi statement being sent from scratch`  

   `var statement = new ADL.XAPIStatement(`

   `new ADL.XAPIStatement.Agent(ADL.XAPIWrapper.hash('mailto:guest@[DOMAIN]'), 'Guest'),`

   `new ADL.XAPIStatement.Verb('http://adlnet.gov/expapi/verbs/launched', 'launched'),`

   `new ADL.XAPIStatement.Activity('https://[URLID]', 'Demo')`

   `);`

4.  Get string from the JSON object.

    `JSON.stringify(statement, null, 4)`



