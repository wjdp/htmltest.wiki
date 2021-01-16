The following table shows HTML tags and attributes that are known to contain URL values and their support in htmltest.

Tag / Attr                        | HTML | Support?                                   | Function
:-------------------------------- | :--- | :----------------------------------------- | :-----------
`a href=url`                      | 4    | ![Yes][fa-check] Yes                       | checkLink
`area href=url`                   | 4    | ![Yes][fa-check] Yes                       | checkGeneric
`audio src=url`                   | 5    | ![Yes][fa-check] Yes                       | checkGeneric
`base href=url`                   | 4    | ![Yes][fa-check] Yes, relative only        | 
`blockquote cite=url`             | 4    | ![Yes][fa-check] Yes                       | checkGeneric
`button formaction=url`           | 5    |                                            |
`del cite=url`                    | 4    | ![Yes][fa-check] Yes                       | checkGeneric
`DOCTYPE`                         | ~    | ![Yes][fa-check] Yes                       | checkDoctype
`embed src=url`                   | 5    | ![Yes][fa-check] Yes                       | checkGeneric
`form action=url`                 | 4    |                                            |
`iframe src=url`                  | 4    | ![Yes][fa-check] Yes                       | checkGeneric
`img src=url`                     | 4    | ![Yes][fa-check] Yes                       | checkImg
`img srcset=url1 res1 url2 res2`  | 5    | ![Planned][fa-clock-o] [Planned][issue-9]  |
`img usemap=url`                  | 4    | ![Yes][fa-check] Yes                       | checkImg
`input formaction=url`            | 5    |                                            |
`input src=url`                   | 4    | ![Yes][fa-check] Yes                       | checkGeneric
`input usemap=url`                | 4    | ![Planned][fa-clock-o] [Planned][issue-19] |
`ins cite=url`                    | 4    | ![Yes][fa-check] Yes                       | checkGeneric
`link href=url`                   | 4    | ![Yes][fa-check] Yes                       | checkLink
`meta http-equiv="refresh"`       | 4    | ![Yes][fa-check] Yes                       | checkMeta 
`object data=url`                 | 4    | ![Yes][fa-check] Yes                       | checkGeneric
`object usemap=url`               | 4    | ![Planned][fa-clock-o] [Planned][issue-19] |
`q cite=url`                      | 4    | ![Yes][fa-check] Yes                       | checkGeneric
`script src=url`                  | 4    | ![Yes][fa-check] Yes                       | checkScript
`source src=url`                  | 5    | ![Yes][fa-check] Yes                       | checkGeneric
`video poster=url`                | 5    | ![Yes][fa-check] Yes                       | checkGeneric
`video src=url`                   | 5    | ![Yes][fa-check] Yes                       | checkGeneric

# Depreciated

The following tag/attribute combinations are known but are depreciated in HTML5 and are therefore unsupported in htmltest.

- `applet archive=url`
- `applet codebase=url`
- `body background=url`
- `frame longdesc=url`
- `frame href=url`
- `head profile=url`
- `iframe longdesc=url`
- `img longdesc=url`
- `object archive=url`
- `object classid=url`
- `object codebase=url`
- `command icon=url`
- `html manifest=url`

[fa-check]: https://github.com/encharm/Font-Awesome-SVG-PNG/raw/master/black/png/16/check.png
[fa-clock-o]: https://github.com/encharm/Font-Awesome-SVG-PNG/raw/master/black/png/16/clock-o.png
[issue-19]: https://github.com/wjdp/htmltest/issues/19
[issue-20]: https://github.com/wjdp/htmltest/issues/20
[issue-9]: https://github.com/wjdp/htmltest/issues/19
