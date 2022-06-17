# Agenda (15/06/2022)

**Participants:**

Alesson, Alessio, Baybars, Bülent, Ciaran, Daniel, Francis

**Discussion:**

Everybody made an introduction since it was the first meeting. People explained why they are interested in having Coqui STT in webassembly (or in general running in browser). There are industry use cases as well as open source community use cases.

Ciaran started by giving a summary of what has been investigated up until now, i.e. the inability to use tf.js due to a lack of feature extractors. Hence with two options 

* Developing js to extend tf.js
* Compiling an external feature extractor (Kaldi or opemsmile) to make it work with tf.js

However Alessio has been compiling the whole Coqui STT repo in webassembly, which would solve the feauture extractor problem and make the whole process more streamlined, evading the necessity to develop feature extractors or chain different tools together. 

Alessio continued with his process. He had managed to compile however through the deactivation of some optimization options. Possibly due to pthread compilation, the API was not working. Throughout the meeting with the input from Ciaran, Alesson and Daniel (who have tried to compile before); Alessio updated his public github and made sure that everybody had access to his latest improvements. 

Alessio's fork https://github.com/Dexterp37/STT/

Participants said depending on their time they will compile and check the code. Baybars asked the basics of the compilation process, which is to follow the Coqui build instructions until here https://stt.readthedocs.io/en/latest/BUILDING.html#compile-language-bindings then do 

```
bazel build --workspace_status_command="bash native_client/bazel_workspace_status_cmd.sh" -c opt --copt="-D_GLIBCXX_USE_CXX11_ABI=0" //native_client:stt_wasm_bindings --verbose_failures
```

However the compilation instructions are being updated and are currently here:
https://github.com/Dexterp37/STT/tree/wasm#temp-how-to-target-webassembly
