After cloning the repository, you can customize Linkzy to make it your own in just a few minutes.  
This section will guide you through the basic steps to update your **name**, **profile picture**, and **social media links**.

### Open the Project:

Once the repository is cloned, open the `index.html` file in your preferred code editor (e.g., VS Code).

---

## Change the Name and Username

In the index.html file, locate the <header> section and update the values:

```html
<h1 class="name">Your Name</h1>
<p class="username">@your.username</p>
```

Replace:

`Your Name` with your full name or nickname.

`@your.username` with your social handle or any identifier.

## Update the Profile Picture

Profile pictures can be loaded in two ways:

- From GitHub (automatic avatar fetch)
- From a local image stored in the project

Open the file `assets/js/main.js` and modify these variables:

```js
const useGithubAvatar = false; // true = use GitHub | false = use local image
const githubUsername = "your-github-username";
const localImagePath = "assets/images/profile.png"; // Local image path
```

Options:

Set `useGithubAvatar = true` and enter your `githubUsername` to use your GitHub avatar.

Or set `useGithubAvatar = false` and place your own image inside `assets/images/`, updating `localImagePath` with the file name.

## Edit Social Media Links

Inside the `<div class="social-links">` section in `index.html`, replace the `href` values with your own profile URLs:

```html
<a href="https://github.com/yourusername" target="_blank">
    <img src="assets/images/github.png" alt="GitHub">
</a>
```

You can:

- Update existing links.
- Remove platforms you don’t use.
- Add more `<a>` blocks for other social networks.

## Update the Main Links

Inside the `<nav class="links">` section in `index.html`, you can add or remove main buttons:

```html
<a href="https://your-link.com" class="link">YOUR BUTTON TEXT</a>
```

Change:

- The `href` attribute to the URL of your choice.
- The text between the `<a>` tags to the label you want.