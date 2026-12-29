# davenger

Davenger is a small, dark Jekyll theme with gold links, a monospaced site title and a single column of posts. The stylesheet is bundled with the theme.

<img src="https://raw.githubusercontent.com/herokong/Davenger-Theme/master/_screenshot/davenger.png"/>

## Installation

Add this line to your Jekyll site's `Gemfile`:

```ruby
gem "davenger"
```

And add this line to your Jekyll site's `_config.yml`:

```yaml
theme: davenger
```

And then execute:

    $ bundle

Or install it yourself as:

    $ gem install davenger

## Usage

Add posts to `_posts` using the filename `YYYY-MM-DD-title.md`. Set `description` in the front matter to write your own preview. Otherwise, the theme uses the post excerpt.

Edit `about.md` for your About page and `_data/home.yml` for the navigation links. Set your title and author in `_config.yml`.

## Contributing

Bug reports and pull requests are welcome on GitHub at https://github.com/herokong/Davenger-Theme. This project is intended to be a safe, welcoming space for collaboration, and contributors are expected to adhere to the [Contributor Covenant](http://contributor-covenant.org) code of conduct.

## Development

To set up your environment to develop this theme, run `bundle install`.

Your theme is setup just like a normal Jekyll site! To test your theme, run `bundle exec jekyll serve` and open your browser at `http://localhost:4000`. This starts a Jekyll server using your theme. Add pages, documents, data, etc. like normal to test your theme's contents. As you make modifications to your theme and to your content, your site will regenerate and you should see the changes in the browser after a refresh, just like normal.

When your theme is released, only the files in `_layouts`, `_includes`, `_sass` and `assets` tracked with Git will be bundled.
To add a custom directory to your theme-gem, please edit the regexp in `davenger.gemspec` accordingly.

## License

The theme is available as open source under the terms of the [MIT License](https://opensource.org/licenses/MIT).

