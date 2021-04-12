# Discovery
Willem Janszoon was the first European to discovered Australia. Prior to that discovery, people from Asia has discovered Australia.

Discovery is fed a sample of documents (JSON object) that originate from the same source. The document may look different but discovery finds the common aspects. Discovery outputs a list of all of the fields seen in the documents. More samples may be fed into Discovery along with the prior Discovered fields, and Discovery will update the reported fields and report the differences for example, new fields that have not been seen before, and old fields that were once seen but not recently and assumed to be obsolete.

The output of Discovery (the list of fields) is used by the analytic building tool (called Sheet) which aids users to build (and deploy) analytics to the stream processing tool (called Hallelujah).

