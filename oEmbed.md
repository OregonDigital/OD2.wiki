A new property for oEmbed URL was added to the FileSet model. Only the URL is stored, and the media player is requested on page load. All descriptive metadata is available. Uses [ruby-oembed](https://github.com/ruby-oembed/ruby-oembed) and [blacklight-oembed](https://github.com/projectblacklight/blacklight-oembed) gems. A 'Manage oEmbeds' page was added to the Dashboard to monitor usage and errors.

## Supported Platforms
* OSU's [MediaSpace](https://media.oregonstate.edu/) (Kaltura)
* [ruby-oembed built-in providers](https://github.com/ruby-oembed/ruby-oembed/blob/master/lib/oembed/providers/builtin_providers.rb)


## Examples

### Video
* https://oregondigital.org/concern/videos/41687j66j
  * oEmbed URL: `https://media.oregonstate.edu/id/0_uvunr0w0?width=640&height=394&playerId=22119142`
  * Notes: larger player size (640x394) than default (400x285)

### Audio