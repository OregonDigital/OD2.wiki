A new property for oEmbed URL was added to the FileSet model. Only the URL is stored, and the media player is requested on page load. All descriptive metadata is available. Uses [ruby-oembed](https://github.com/ruby-oembed/ruby-oembed) and [blacklight-oembed](https://github.com/projectblacklight/blacklight-oembed) gems. A 'Manage oEmbeds' page was added to the Dashboard to monitor usage and errors.

Supported Platforms:
* OSU's [MediaSpace](https://media.oregonstate.edu/) (Kaltura)
* [ruby-oembed built-in providers](https://github.com/ruby-oembed/ruby-oembed/blob/master/lib/oembed/providers/builtin_providers.rb)