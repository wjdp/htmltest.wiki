<img src="https://d33wubrfki0l68.cloudfront.net/c38c7334cc3f23585738e40334284fddcaf03d5e/2e17c/images/hugo-logo-wide.svg" align="right" height="73px" />

[Hugo](https://gohugo.io) is a popular static site generator written in Go. 

## Basic Usage

First, generate your site using `hugo`. By default it stores the built output in a subfolder `public/`, but this can be configured using the `publishDir` variable in hugo's config file. All hugo options are outlined here: [Hugo Configuration](https://gohugo.io/getting-started/configuration/)

Assuming you published to the `public` folder, you can just run `htmltest public` to run over your built source, but if you want to configure htmltest further, it will need its own config file.

A `.htmltest.yml` in the root of your project with the following will get you going.

```yaml
DirectoryPath: public
```

All configuration options are outlined on the site's main git page [here](https://github.com/wjdp/htmltest)

## Articles

- [Hugo the Great - CI with Hugo and Azure DevOps](https://developer.rackspace.com/blog/Hugo-the-Great-CI-with-Hugo-and-Azure-DevOps/)