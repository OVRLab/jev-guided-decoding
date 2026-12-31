# Sources and external terms

OVRLab's inference software is MIT-licensed. No additional model training was
performed for this release; there are no training data or fitted weights in it.
The frozen IBM base model is `ibm-granite/granite-4.0-1b`, revision
`6a7381ba1f54d684ff508d991aeb7dc580157103`, separately licensed Apache 2.0 and
downloaded from its original publisher. Jev 1.13.0 remains a TypeSafe-hosted
service; users supply their own credentials and pay provider charges.

The generation path derives from the source files identified in
`source_manifest.json`. The tokenizer and Transformers/PyTorch implementations
remain separate dependencies under their respective licenses. `example.json`
is an authored arithmetic demonstration, not a benchmark record. This release
contains no source benchmark questions, labels or generated benchmark answers.
