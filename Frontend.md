## General CSS

NerdScout primarily uses the font [Poppins](https://fonts.google.com/specimen/Poppins), which should automatically be applied to all textual elements. 

Attempt to only use the colors defined in `static/stylesheets/base.css`, and add new colors there as needed.

The design of NerdScout primarily focuses on "cards" to hold and separate elements. These cards are darker in color than the background, don't have a distinct border, and have rounded corners. The card class in `main.css` contains the basic styling for these.

When possible, reuse styles across pages. Important or useful styles are stored and should be stored in `main.css`.

## submit.html, submit.js, submit.css

These are `templates/match/submit.html`, `static/javascript/submit.js`, and `static/stylesheets/submit.css`.

This is one of the more important pages, where members will actually do their scouting. Very little code will carry across games. In some cases it may be the most productive to delete most or all of the previous games code when creating the new one.

### Functionality

The most important part of submit.js is the submission function (named `submitData` as of writing). All of the scouting data must be packaged into a JSON format, turned into a string, and sent as a post request to the current URL. That functionality looks like this:
```javascript
rawData = {
        "matchNum": matchNum,
        "compLevel": compLevel,
        "setNum": setNum, 
        "robot": robot,
        // Rest of the data in the same format as the backend
        ...
};
data = JSON.stringify(rawData);
console.log(rawData);
console.log(data);
fetch(window.location.href, {
    method: "POST",
    body: data, 
    headers: {
        "Content-type": "application/json; charset=UTF-8"
    }
}).then(response =>{
    if (response.ok){
        alert("Successfully submitted");
        redirect_to_match();
    } else{
        alert("There was an error submitting.");
    }
});
```

Other Javascript may be necessary for certain input elements (for example sliders or timers), and information about how to implement those can likely be found on the internet.

### Styling

Little can be said about how the page should look that carries over across games. Still, there are a few things that are very important.

- Assure that the current match and team are easily visible so that scouts can accurately ensure they are scouting the right robot
- Inputs should be ordered chronologically to when they happen in a match, and different sections should be clearly labeled, separated, and most importantly easy to navigate between.
- Inputs should be clear enough and easy/intuitive enough to use so that scouts can focus more on the match
- Attempt to use as little Javascript as possible in order to minimize both load time and possible performance overhead
- Favor the use of Jinja whenever possible (e.g. repeated elements with minimal or simple differences, elements that only vary between matches, etc)

## match.html, match.css, match.js

These are `templates/match/match.html`, `static/javascript/match.js`, and `static/stylesheets/match.css`.

This is also a very important page, being where match results are easily available.

For the most part Javascript should be minimal, only existing for some more sophisticated styling as needed. The `set_team`, `get_results_div`, and `set_visible` functions in `match.js` are used to handle the switching between the different teams, so make sure those stay when updating the code.

The only part that should be changing is the actual data portion of match.html and its related styles, which exist on the inside of a few Jinja loops. You can review the loops themselves for the variables given, as well as look at the backend function for this page to view their structure. The html inside the loop will mostly need to completely change between games, all except the comments at the end and any other information that isn't game specific.