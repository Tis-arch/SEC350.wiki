## Quick Nav Tips for Graylog

In Graylog, under Stream/Indices, you can make a new index. In Streams, you can also make a stream (duh) to add the index to.

Under Streams, as well, you can change the rules around a bit to make your filters more specific.

In your Streams, you can also manage Extractors.

## Extractors

Under add extractor, select get started, them Message ID. Copy a message that meets the requirements of your stream. Then, the message will be loaded and you can select the grok pattern info there to implement to your stream.

I used these for my authentication stream rules for my extractors for invalid SSH entry.

` invalid user\s*%{USERNAME:sshd_invalid_user}? from %{IP:sshd_client_ip}`

Mind the space behind invalid, it is necessary to make it work.