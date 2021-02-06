Defining and utilizing custom tags is as easy as 1,2,3.

## Define Custom Tags
Define your custom tags in another file that is accessible from your original, in our case we'll call this `tags.json`.

Now, define your tags in an array like so:
```
[
{ "tag":"header", "value":"<h1>FLSE</h1><button>About</button><button>Contact</button>"},
{ "tag":"footer", "value":"<p>This is the site footer</p>" }
]
```

## Import Custom Tags
You'll need to now import your tags into the file you want to drop them into, so FLSE knows what to do with them.
Add the following tag to the bottom of your page:

`<flseimport src="tags.json" type="components"/>`

`components` means we'll be importing downloadable components, however don't be confused as they are not the same as `<flsehtmlcomponent>`.

## Use Custom Tags
Now, you can use your custom tags freely, like so:

```
<header></header>
...content...
<footer></footer>
```