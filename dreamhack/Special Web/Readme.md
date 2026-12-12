# Special Web

Category: Web Exploit

Vuln: [mXSS](https://cure53.de/fp170.pdf) - [CVE-2021-23980](https://bugzilla.mozilla.org/show_bug.cgi?id=1689399)

# Analysis
+ Create a `key` variable containing a random hex code generated when the challenge starts
+ endpoint `/`: the server checks the value of `membership` in the cookie; if it matches the value of the key, it displays the `flag`
+ Function `clean`: uses the [bleach](https://pypi.org/project/bleach/) function to sanitize the passed string. Note: bleach is set with `strip_comments=Fals`
+ Function `read_url`: creates a Chrome bot; the bot accesses `http://127.0.0.1:5000`, then adds the cookie to the bot with the value of the `key` variable, and then accesses the passed URL
+ endpoint `/event`: takes user input via the `msg` parameter, then calls the `clean` function to sanitize the input, and then renders it
+ endpoint `/send`: takes user input via the `name` parameter, assigns the value of the `url` variable to `http://127.0.0.1:5000/event?msg=` + `name`, then calls the `read_url` function with the passed parameter being the `url` variable
# Exploit
+ Here I only analyze the working mechanism of [CVE-2021-23980](https://bugzilla.mozilla.org/show_bug.cgi?id=1689399):
    + The vulnerability relies on the difference between the HTML Namespace and the Foreign Namespace (`<svg>`, `<math>`)
    + Look at the two images below:

      + Image 1: <img width="356" height="305" alt="image" src="https://github.com/user-attachments/assets/692da897-4684-4211-9ab0-7be71d6ffe9d" />


      + Image 2: <img width="470" height="310" alt="image" src="https://github.com/user-attachments/assets/5bfc7cf0-5b20-4d86-9869-7297516a3683" />
    
    + In normal HTML, tags like `<style>` are parsed in Raw Text mode.
 Inside it, the browser treats everything as plain text — even the opening comment character `<!--` has no effect; the tag only closes when it encounters the exact `</style>` (See image 1)
    + However, when `<style>` is inside Foreign Content (`<svg>` or `<math>`), the rules switch to something close to XML: the browser recognizes HTML comments (`<!-- ... -->`) inside `<style>` (See image 2)
    + Next is the HTML 5 rule for handling the `<p>` tag inside `<math>`, see the image:

      <img width="285" height="515" alt="image" src="https://github.com/user-attachments/assets/a9359600-7e11-41c2-bcda-e07fc8d42ec3" />

    + As can be seen, when HTML 5 processes and builds the DOM, it automatically pushes the `p` tag outside and immediately closes the math tag
    + When bleach processes the string, if it sees a `</p>` tag without an opening tag, it automatically adds one to create a valid tag pair:
 
    + <img width="428" height="61" alt="image" src="https://github.com/user-attachments/assets/fdb87242-404e-4957-9d96-32f0471d1df4" />

    + The CVE exploit string: send a payload of the form: `<math></p><style><!--</style><payload>--></style></math>` (the math tag can be replaced with an svg tag, and the p tag with a similar tag such as br)
+ Build the payload and send it to `/send` to get the cookie, then go to `/` to get the flag
