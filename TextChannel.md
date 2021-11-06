A patched version of the Discordia TextChannel class and its inherited classes;
 namely GuildTextChannel and PrivateChannel.

*See Discordia Client for full documentations.
Only Patched methods and getters are documented here.*

## Methods

### sendComponents(content, components)

| Parameter | Type |
|-|-|
| content | string/table |
| components | Components-Resolvable/table |

Sends a new message with provided components attached to it. `content` is equivalent to
`TextChannel:send(content)`. `components` can be any Components Resolvable,
or a raw table that represents a [Discord Component](https://discord.com/developers/docs/interactions/message-components#component-object).
Returns the newly sent Message.

*This method always makes an HTTP request.*

**Returns:** [[Message]]

----

