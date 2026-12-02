source "https://rubygems.org"

# Note this is not built with GH Pages so there is more freedom to get newer gems.

gem "jekyll", "~> 4.2"
gem "webrick", "~> 1.8"

# Includes jekyll-feed and jekyll-seo plugins.
gem "minima", "~> 2.5"

group :jekyll_plugins do
  gem "jekyll-sitemap", "~> 1.4"
  gem "jekyll-resize", git: "https://github.com/MichaelCurrin/jekyll-resize"
end


# Fix Netlify build errors.
# Where google-protobuf cannot be installed.
gem "rake"
# From Ruby 3.4 this must be explicitly required for liquid to use it.
gem "bigdecimal"
