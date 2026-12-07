# Stylish Color
Category: Web exploit

Difficulty: Gold - IV

Exploit chain: [CSS Injection](https://hacktricks.wiki/en/pentesting-web/xs-search/css-injection/index.html?highlight=css%20injection#css-injection)

-----------
# Analysis
+ `build_hidden_page`: builds an in-memory HTML string (never rendered to the client) using BeautifulSoup. It contains an `<input id="flag">` whose value is the flag, and a sibling `<div id="oracle">`.
+ `apply_css`:
  + Parses the submitted CSS with tinycss2
  + Uses soupsieve to check whether the selector matches `#oracle`
  + If it matches → takes the value of `background` / `background-color` as the result returned to the user
+ `/submit` route: receives the CSS rule via the `css` form field and runs the functions above
+ Only the properties `background` and `background-color` are allowed

# Exploit
+ Use a CSS injection payload to brute-force the flag:
  ```css
  #flag[value^="DH{"] ~ #oracle { background-color: red; }
  ```
+ The payload means: find the element with id `flag` and check if its value starts with `"DH{"`, then apply `background-color: red` to the sibling element with id `oracle`.
+ Write a Python script to extract the flag character by character:
  ```
  DH{y0u_h4v3_a_c55_***************}
  ```
