# frozen_string_literal: true

source "https://rubygems.org"

# Jekyll static site generator.
# Jalankan situs secara lokal dengan:
#
#   bundle install
#   bundle exec jekyll serve
#
gem "jekyll", "~> 4.3"

# Plugin Jekyll yang dipakai situs ini.
# Pastikan daftar ini sinkron dengan `plugins:` di _config.yml.
group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.17"
  gem "jekyll-readme-index", "~> 0.3"
  gem "jekyll-relative-links", "~> 0.7"
  gem "jekyll-sitemap", "~> 1.4"
  gem "jemoji", "~> 0.13"
end

# Windows dan JRuby tidak menyertakan file zoneinfo,
# jadi bundle gem tzinfo-data.
platforms :windows, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end

# Mempercepat file watcher (`jekyll serve`) di Windows.
gem "wdm", "~> 0.2", platforms: :windows

# Kunci http_parser.rb ke v0.6.x untuk JRuby.
gem "http_parser.rb", "~> 0.6.0", platforms: :jruby
