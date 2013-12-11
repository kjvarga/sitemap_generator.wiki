### Method 1: For multi domains, one sitemap per locale, requires nginx (or any url rewrite)
[This gist](https://gist.github.com/4341237) shows how it's possible to setup sitemap generation and use nginx to point identical urls on different domains to a different sitemaps.


### Method 2: For single domain and locale in subdirectory, one sitemap for all locales 
If you only have one domain and have locale in subdirectory form (e.g. `www.example.com/en/content`)  
Which requires the use of `default_url_options`  
Use [another gist](https://gist.github.com/PikachuEXE/7819164)