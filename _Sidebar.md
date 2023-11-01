- <strong><a href="#the-koboldcpp-faq-and-knowledgebase"
  id="toc-the-koboldcpp-faq-and-knowledgebase">The KoboldCpp FAQ and
  Knowledgebase</a></strong>
  - <strong><a href="#introduction" id="toc-introduction">Introduction</a></strong>
    - <a href="#what-is-koboldcpp" id="toc-what-is-koboldcpp">What is
      KoboldCpp?</a>
  - <strong><a href="#getting-an-ai-model-file"
    id="toc-getting-an-ai-model-file">Getting an AI model file</a></strong>
    - <a
      href="#what-models-does-koboldcpp-support-what-architectures-are-supported"
      id="toc-what-models-does-koboldcpp-support-what-architectures-are-supported">What
      models does KoboldCpp support? What architectures are
      supported?</a>
    - <a
      href="#where-can-i-find-or-download-gguf-and-ggml-models-for-koboldcpp"
      id="toc-where-can-i-find-or-download-gguf-and-ggml-models-for-koboldcpp">Where
      can I find or download GGUF and GGML models for KoboldCpp?</a>
    - <a href="#whats-the-difference-between-gguf-and-ggml-formats"
      id="toc-whats-the-difference-between-gguf-and-ggml-formats">What’s
      the difference between GGUF and GGML formats</a>
    - <a
      href="#what-are-the-differences-between-the-different-files-for-each-model-do-i-need-them-all-which-quantization-f16-q4_0-q5_1"
      id="toc-what-are-the-differences-between-the-different-files-for-each-model-do-i-need-them-all-which-quantization-f16-q4_0-q5_1">What
      are the differences between the different files for each model? Do I
      need them all? Which Quantization? F16? Q4_0? Q5_1?</a>
  - <strong><a href="#quick-start" id="toc-quick-start">Quick Start</a></strong>
    - <a
      href="#how-do-i-get-started-with-koboldcpp-what-do-i-need-how-do-i-compile-koboldcpp-from-source-code"
      id="toc-how-do-i-get-started-with-koboldcpp-what-do-i-need-how-do-i-compile-koboldcpp-from-source-code">How
      do I get started with KoboldCpp? What do I need? How do I compile
      KoboldCpp from source code?</a>
  - <strong><a href="#koboldcpp-general-usage-and-troubleshooting"
    id="toc-koboldcpp-general-usage-and-troubleshooting">KoboldCpp General
    Usage and Troubleshooting</a></strong>
    - <a
      href="#i-dont-want-to-use-the-gui-launcher.-how-to-use-the-command-lineterminal-with-extra-parameters-to-launch-koboldcpp"
      id="toc-i-dont-want-to-use-the-gui-launcher.-how-to-use-the-command-lineterminal-with-extra-parameters-to-launch-koboldcpp">I
      don’t want to use the GUI launcher. How to use the ‘command
      line/terminal’ with extra parameters to launch koboldcpp?</a>
    - <a href="#how-do-i-see-the-available-commands-and-how-to-use-them"
      id="toc-how-do-i-see-the-available-commands-and-how-to-use-them">How
      do I see the available commands and how to use them?</a>
    - <a href="#how-much-ramvram-do-i-need-to-run-koboldcpp-what-about-my-gpu"
      id="toc-how-much-ramvram-do-i-need-to-run-koboldcpp-what-about-my-gpu">How
      much RAM/VRAM do I need to run Koboldcpp? What about my
      GPU?</a>
    - <a
      href="#what-does-gpu-layer-offloading-do-how-many-layers-can-i-offload"
      id="toc-what-does-gpu-layer-offloading-do-how-many-layers-can-i-offload">What
      does GPU layer offloading do? How many layers can I
      offload?</a>
    - <a href="#how-can-i-run-koboldcpp-on-my-android-phone"
      id="toc-how-can-i-run-koboldcpp-on-my-android-phone">How can I
      run KoboldCpp on my android phone?</a>
    - <a
      href="#what-are-my-options-to-make-it-go-faster-cublasclblastopenblasmetalacceleraterocmvulkan"
      id="toc-what-are-my-options-to-make-it-go-faster-cublasclblastopenblasmetalacceleraterocmvulkan">What
      are my options to make it go FASTER?
      (CuBLAS/CLblast/OpenBLAS/Metal/Accelerate/ROCm/Vulkan)</a>
    - <a
      href="#what-values-do-i-put-for-the---useclblast-platform-device-command"
      id="toc-what-values-do-i-put-for-the---useclblast-platform-device-command">What
      values do I put for the <code>--useclblast [platform] [device]</code>
      command?</a>
    - <a
      href="#how-do-i-run-koboldcpp-on-a-different-device-than-my-pc-over-the-network-remote-play"
      id="toc-how-do-i-run-koboldcpp-on-a-different-device-than-my-pc-over-the-network-remote-play">How
      do I run KoboldCpp on a different device than my PC over the network?
      Remote play?</a>
    - <a
      href="#what-port-does-koboldcpp-use-how-do-i-change-the-port-that-koboldcpp-uses"
      id="toc-what-port-does-koboldcpp-use-how-do-i-change-the-port-that-koboldcpp-uses">What
      port does Koboldcpp use? How do I change the port that koboldcpp
      uses?</a>
    - <a
      href="#how-do-i-use-streaming-what-are-the-types-of-streaming-supported"
      id="toc-how-do-i-use-streaming-what-are-the-types-of-streaming-supported">How
      do I use streaming? What are the types of streaming
      supported?</a>
    - <a
      href="#how-to-choose-how-many-threads-to-use-what-about---blasthreads"
      id="toc-how-to-choose-how-many-threads-to-use-what-about---blasthreads">How
      to choose how many threads to use? What about
      <code>--blasthreads</code>?</a>
    - <a href="#what-is-blas-what-is-blasbatchsize-how-does-it-affect-me"
      id="toc-what-is-blas-what-is-blasbatchsize-how-does-it-affect-me">What
      is BLAS? What is blasbatchsize? How does it affect me?</a>
    - <a href="#what-is-mirostat-how-do-i-use-it"
      id="toc-what-is-mirostat-how-do-i-use-it">What is Mirostat? How
      do I use it?</a>
    - <a href="#what-is-grammar-sampling"
      id="toc-what-is-grammar-sampling">What is Grammar
      Sampling</a>
    - <a href="#what-is---config-what-are-.kcpps-files"
      id="toc-what-is---config-what-are-.kcpps-files">What is
      <code>--config</code>? What are .kcpps files?</a>
    - <a href="#what-is---multiuser-mode"
      id="toc-what-is---multiuser-mode">What is
      <code>--multiuser</code> mode?</a>
    - <a href="#what-is---foreground"
      id="toc-what-is---foreground">What is
      <code>--foreground</code></a>
    - <a href="#how-to-use---onready"
      id="toc-how-to-use---onready">How to use
      <code>--onready</code></a>
    - <a href="#how-do-i-stop-my-model-from-generating-specific-symbol-e.g."
      id="toc-how-do-i-stop-my-model-from-generating-specific-symbol-e.g.">How
      do I stop my model from generating (specific symbol),
      e.g. <code>[</code></a>
    - <a href="#what-is-smart-context"
      id="toc-what-is-smart-context">What is Smart
      Context?</a>
    - <a
      href="#how-do-i-make-the-ai-handle-longer-context-than-2048-also-the-kobold-lite-max-context-slider-only-goes-up-to-2048-my-koboldcpp-crashed-while-processing-a-long-prompt-how-do-i-increase-context-size"
      id="toc-how-do-i-make-the-ai-handle-longer-context-than-2048-also-the-kobold-lite-max-context-slider-only-goes-up-to-2048-my-koboldcpp-crashed-while-processing-a-long-prompt-how-do-i-increase-context-size">How
      do I make the AI handle longer context than 2048? Also, the Kobold Lite
      max context slider only goes up to 2048 / My koboldcpp crashed while
      processing a long prompt / How do I increase context size?</a>
    - <a
      href="#what-is-rope-config-what-is-ntk-aware-scaling-what-values-to-use-for-rope-config"
      id="toc-what-is-rope-config-what-is-ntk-aware-scaling-what-values-to-use-for-rope-config">What
      is RoPE config? What is NTK-Aware scaling? What values to use for RoPE
      config?</a>
    - <a href="#what-is-mmap" id="toc-what-is-mmap">What is
      mmap</a>
    - <a href="#what-is-mlock" id="toc-what-is-mlock">What is
      mlock</a>
    - <a href="#how-do-i-use-multiple-gpus"
      id="toc-how-do-i-use-multiple-gpus">How do I use multiple
      GPUs?</a>
    - <a href="#what-does-lowvram-do-for-cublas"
      id="toc-what-does-lowvram-do-for-cublas">What does lowvram do
      for CuBLAS</a>
    - <a href="#what-does-quantized-mat-mul-mmq-do-for-cublas"
      id="toc-what-does-quantized-mat-mul-mmq-do-for-cublas">What does
      Quantized Mat Mul (MMQ) do for CuBLAS</a>
    - <a href="#the-program-just-closes-and-nothing-is-shown."
      id="toc-the-program-just-closes-and-nothing-is-shown.">The
      program just closes and nothing is shown.</a>
    - <a
      href="#my-ai-continues-rambling-writing-rambling-after-it-should-have-stopped-generating-what-does-unban-tokens-do"
      id="toc-my-ai-continues-rambling-writing-rambling-after-it-should-have-stopped-generating-what-does-unban-tokens-do">My
      AI continues rambling / writing rambling after it should have stopped
      generating / What does Unban Tokens do?</a>
    - <a href="#my-model-is-generating-nonsenserubbish-output"
      id="toc-my-model-is-generating-nonsenserubbish-output">My model
      is generating nonsense/rubbish output!</a>
    - <a
      href="#my-koboldcpp-crashed-whiled-loading-a-model-winerror-i-think-i-dont-have-avx2-old-cpu-help-what-is-noavx2"
      id="toc-my-koboldcpp-crashed-whiled-loading-a-model-winerror-i-think-i-dont-have-avx2-old-cpu-help-what-is-noavx2">My
      koboldcpp crashed whiled loading a model / WinError / I think I don’t
      have AVX2 / Old CPU help / What is NoAvx2</a>
    - <a
      href="#i-saw-some-error-message-about-not-enough-space-in-the-scratch-memory-context-memory-failed-allocation"
      id="toc-i-saw-some-error-message-about-not-enough-space-in-the-scratch-memory-context-memory-failed-allocation">I
      saw some error message about not enough space in the scratch memory /
      context memory / failed allocation</a>
    - <a href="#koboldcpp-is-not-working-on-windows-7."
      id="toc-koboldcpp-is-not-working-on-windows-7.">Koboldcpp is not
      working on windows 7.</a>
    - <a href="#my-ggml-model-is-detected-as-the-wrong-typeversion"
      id="toc-my-ggml-model-is-detected-as-the-wrong-typeversion">My
      GGML model is detected as the wrong type/version</a>
  - <strong><a href="#kobold-lite-web-ui" id="toc-kobold-lite-web-ui">Kobold Lite
    Web UI</a></strong>
    - <a href="#what-is-kobold-lite-how-do-i-use-it"
      id="toc-what-is-kobold-lite-how-do-i-use-it">What is Kobold
      Lite? How do I use it?</a>
    - <a href="#basic-modes-of-kobold-lite"
      id="toc-basic-modes-of-kobold-lite">Basic Modes of Kobold
      Lite</a>
    - <a href="#ui-style-select" id="toc-ui-style-select">UI Style
      Select</a>
    - <a
      href="#what-are-samplers-how-do-i-change-or-disable-them-what-are-the-best-samplers"
      id="toc-what-are-samplers-how-do-i-change-or-disable-them-what-are-the-best-samplers">What
      are samplers? How do I change or disable them? What are the best
      samplers?</a>
    - <a
      href="#what-is-sampler-order-what-is-the-best-sampler-order-i-got-a-warning-for-bad-suboptimal-sampler-orders."
      id="toc-what-is-sampler-order-what-is-the-best-sampler-order-i-got-a-warning-for-bad-suboptimal-sampler-orders.">What
      is sampler order? What is the best sampler order? I got a warning for
      bad suboptimal sampler orders.</a>
    - <a href="#what-are-custom-presets"
      id="toc-what-are-custom-presets">What are custom
      presets?</a>
    - <a href="#max-ctx.-tokens-context-size"
      id="toc-max-ctx.-tokens-context-size">Max Ctx. Tokens (Context
      Size)</a>
    - <a href="#amount-to-generate" id="toc-amount-to-generate">Amount
      to Generate</a>
    - <a href="#token-streaming" id="toc-token-streaming">Token
      Streaming</a>
    - <a href="#trim-whitespace" id="toc-trim-whitespace">Trim
      Whitespace</a>
    - <a href="#trim-sentences" id="toc-trim-sentences">Trim
      Sentences</a>
    - <a href="#eos-token-ban" id="toc-eos-token-ban">EOS Token
      Ban</a>
    - <a href="#placeholder-tags"
      id="toc-placeholder-tags">Placeholder Tags</a>
    - <a href="#persist-autosave-session"
      id="toc-persist-autosave-session">Persist Autosave
      Session</a>
    - <a href="#save-file-includes-settings"
      id="toc-save-file-includes-settings">Save File Includes
      Settings</a>
    - <a href="#show-rename-save-file"
      id="toc-show-rename-save-file">Show Rename Save
      File</a>
    - <a href="#autoscroll-text" id="toc-autoscroll-text">Autoscroll
      Text</a>
    - <a href="#invert-colors" id="toc-invert-colors">Invert
      Colors</a>
    - <a href="#chatstory---idle-responses"
      id="toc-chatstory---idle-responses">Chat/Story - Idle
      Responses</a>
    - <a href="#chat---multiline-replies"
      id="toc-chat---multiline-replies">Chat - Multiline
      Replies</a>
    - <a href="#chat---continue-bot-replies"
      id="toc-chat---continue-bot-replies">Chat - Continue Bot
      Replies</a>
    - <a href="#chat---your-name-ai-name"
      id="toc-chat---your-name-ai-name">Chat - Your Name / AI
      Name</a>
    - <a href="#instruct---start-and-end-sequence"
      id="toc-instruct---start-and-end-sequence">Instruct - Start and
      End Sequence</a>
    - <a href="#instruct---enable-markdown"
      id="toc-instruct---enable-markdown">Instruct - Enable
      Markdown</a>
    - <a href="#adventure---adventure-prompt"
      id="toc-adventure---adventure-prompt">Adventure - Adventure
      Prompt</a>
    - <a href="#how-do-i-make-the-ai-remember-things"
      id="toc-how-do-i-make-the-ai-remember-things">How do I make the
      AI remember things?</a>
    - <a href="#what-are-stop-sequences-stopping-tokens"
      id="toc-what-are-stop-sequences-stopping-tokens">What are stop
      sequences (stopping tokens)?</a>
    - <a href="#what-are-the-buttons-above-the-user-text-input-box"
      id="toc-what-are-the-buttons-above-the-user-text-input-box">What
      are the buttons above the user text input box?</a>
    - <a
      href="#my-chat-mode-is-malfunctioning.-how-do-i-stop-the-ai-from-replying-as-myself"
      id="toc-my-chat-mode-is-malfunctioning.-how-do-i-stop-the-ai-from-replying-as-myself">My
      chat mode is malfunctioning. How do I stop the AI from replying as
      myself?</a>
    - <a
      href="#my-ai-response-is-very-short-the-ai-response-in-the-console-is-longer-some-words-got-trimmed-from-the-terminal-to-the-ui."
      id="toc-my-ai-response-is-very-short-the-ai-response-in-the-console-is-longer-some-words-got-trimmed-from-the-terminal-to-the-ui.">My
      AI response is very short / the AI response in the console is longer,
      some words got trimmed from the terminal to the UI.</a>
    - <a href="#what-file-formats-does-kobold-lite-support"
      id="toc-what-file-formats-does-kobold-lite-support">What file
      formats does Kobold Lite support?</a>
    - <a
      href="#where-can-i-find-the-source-code-for-kobold-lite-what-about-the-online-version"
      id="toc-where-can-i-find-the-source-code-for-kobold-lite-what-about-the-online-version">Where
      can I find the source code for Kobold Lite? What about the online
      version?</a>
  - <strong><a href="#koboldcpp-integrations"
    id="toc-koboldcpp-integrations">KoboldCpp Integrations</a></strong>
    - <a
      href="#what-is-koboldai-united-how-to-use-koboldai-client-kobold-united"
      id="toc-what-is-koboldai-united-how-to-use-koboldai-client-kobold-united">What
      is KoboldAI United? How to use KoboldAI Client / Kobold
      United?</a>
    - <a
      href="#what-is-horde-how-do-i-use-it-how-do-i-share-my-model-with-horde"
      id="toc-what-is-horde-how-do-i-use-it-how-do-i-share-my-model-with-horde">What
      is Horde? How do I use it? How do I share my model with
      Horde?</a>
    - <a
      href="#what-is-sillytavern-what-is-pygmalion-what-is-agnaistic-how-do-i-use-them"
      id="toc-what-is-sillytavern-what-is-pygmalion-what-is-agnaistic-how-do-i-use-them">What
      is SillyTavern? What is Pygmalion? What is Agnaistic? How do I use
      them?</a>
    - <a
      href="#how-can-i-use-the-kobold-api-is-there-an-api-reference-how-does-the-koboldcpp-api-differ-from-the-koboldai-united-api"
      id="toc-how-can-i-use-the-kobold-api-is-there-an-api-reference-how-does-the-koboldcpp-api-differ-from-the-koboldai-united-api">How
      can I use the Kobold API? Is there an API reference? How does the
      KoboldCpp API differ from the KoboldAI United API?</a>
    - <a href="#is-there-an-openai-api"
      id="toc-is-there-an-openai-api">Is there an OpenAI
      API?</a>
    - <a href="#are-my-chats-private-what-is-with-the-share-button"
      id="toc-are-my-chats-private-what-is-with-the-share-button">Are
      my chats private? What is with the Share button?</a>
    - <a href="#useful-links-and-references"
      id="toc-useful-links-and-references">Useful Links and References</a>
    - <a href="#other-established-resources"
      id="toc-other-established-resources">Other established resources</a>
    - <a href="#misc.-guides" id="toc-misc.-guides">Misc. Guides</a>
    - <a href="#notable-forks-they-may-have-special-features"
      id="toc-notable-forks-they-may-have-special-features">Notable Forks
      (They may have special features)</a>