Import the module in the configuration of the site or module:

```yaml
module:
  imports:
    - path: github.com/faetools/module-images
```

Images in Markdown need nothing else. The image is a file in the page's folder, or an address to fetch it from as the site is built:

```markdown
![A puppy in the grass](puppy.jpg)
```

Two shortcodes do more. `img` takes a size and a class. `figure` adds a caption, a credit and a licence:

```go-html-template
{{< img src="puppy.jpg" alt="A puppy in the grass" width=190 >}}

{{< figure
	src="puppy.jpg"
	alt="A puppy in the grass"
	caption="A puppy on its first walk"
	attr="Jane Doe"
	license="CC BY 4.0"
	licenselink="https://creativecommons.org/licenses/by/4.0/"
>}}
```

Without a description, the name of the file becomes the image's alternative text.

### Icons

`{{ partial "head/icons" . }}` in the head of each page links the site's icons, in every size browsers and phones ask for. They are made from the logo, a file next to the home page or in `assets/`:

```yaml
params:
  logo:
    - example-logo.jpg
```

### Featured images

A page names its featured image in its front matter:

```yaml
featuredMedia:
  - puppy.jpg
```

`{{ partial "img/featured" . }}` returns it as it is and in the sizes for Facebook and X. With `params.debug.missingThumbnails`, the build warns of each page without one.
