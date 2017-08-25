<img src="https://discourse.gohugo.io/uploads/gohugo/45/26e2c8c78cd649dc.png" align="right" height="73px" />

[Hugo](https://gohugo.io) is a popular static site generator written in Go. By default it stores the built output in a subfolder `public/`.

## Basic Usage

You can just run `htmltest public` to run over your built source, but if you want to configure the tool further you'll need a config file.

A `.htmltest.yml` in the root of your project with the following will get you going.

```yaml
DirectoryPath: public
```