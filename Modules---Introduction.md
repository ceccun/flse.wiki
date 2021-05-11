Modules in FLSE allow you to create fast, interactive components that are generated through Javascript.
This Wiki page will take you through etiquettes and principles of using and writing Modules.

# Safety
FLSE has protections built in to warn you against common threats and attacks.

However, we know that not every protection system is 100% safe, workarounds exist and things can always slip through the cracks. This section is dedicated to keeping you safe and secure with using Third-Party Modules on FLSE.

## Pay Attention To The Warnings
FLSE will warn you when a security vulnerability has been detected in a module you're attempting to import. FLSE will not act upon the warnings, these warnings are only an indicator for you, the developer, to check the module you are importing or rewrite it.

![Warnings on the Firefox DevTools from FLSE.](https://i.imgur.com/KapuVlc.png)

The engine can only detect simple obvious attempts and methods that would be used to attack the page, meaning more obscure methods of attacking a page may not trigger a warning.

The modules implementation in the FLSE engine has been designed in a way that restricts the amount of time a module can run by default.

# Performance
FLSE is constantly being improved and evolved with performance patches and updates. Modules are designed to run fast and snappily when they're called. There are often some notable performance delays when importing and running modules, these include:
- Requests
- External Modules
- Poor Cache Management

To eliminate these, you can use things like a [preload](https://developer.mozilla.org/en-US/docs/Web/HTML/Preloading_content "preload") to help content and modules run significantly faster.

## Keep Modules Direct & Simple
Try to refrain your modules from calling long scripts and using the stack for too long as this could keep your module content from loading. Keeping code direct and simple often equals to best performance.

## Return Now, Resolve Later
If your module is complex, you may need to rewrite it to return something earlier than expected, and resolve it later to avoid an empty element for too long. Some examples of what you can do to fill the gap after return and during resolve include:
- Skeleton UI Loading
- Lazy Loading
- Boring "Loading" Text (yuck)

# Convenience
You may find that splitting individual components into modules works best for you, however sometimes too many modules firing off at the same time may bring a notable performance impact during transit on slower connections, which may impact loading times on your pages.