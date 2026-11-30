Support the HTTP/1.0 ``Connection: keep-alive`` pseudo-standard: a
connection to a HTTP/1.0 peer is now re-used when both sides
explicitly send ``Connection: keep-alive`` and the response has a
self-defined length. As a server, h11 automatically adds
``Connection: keep-alive`` to responses that meet these conditions.
