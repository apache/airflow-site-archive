# Package apache-airflow-providers-common-ai

AI/LLM hooks and operators for Airflow pipelines using [pydantic-ai](https://ai.pydantic.dev/).

This is detailed commit list of changes for versions provider package: `common.ai`.
For high-level changelog, see [package information including changelog](index.html.md).

## 1.3.0

Latest change: 2026-12-05

| Commit | Committed | Subject |
|---|---|---|
| [c88d955d05](https://github.com/apache/airflow/commit/c88d955d0502b15c579e758ea8aeee773e9553f5) | 2026-12-05 | `Prepare providers release 2026-12-01 (#77912)` |
| [4ce48d7925](https://github.com/apache/airflow/commit/4ce48d7925c8c44ede498653427c29fa11c4bd2e) | 2026-12-04 | `Add Markdown pages and llms.txt generation for Common AI provider docs (#74536)` |
| [2146491660](https://github.com/apache/airflow/commit/2146491660f29e108a81b24f2197066f10c9b41c) | 2026-12-03 | `Import task in the Common AI retry policy example (#77974)` |
| [1312606d8f](https://github.com/apache/airflow/commit/1312606d8fdf1ce242f31d1e9b265842d3d624b6) | 2026-12-03 | `Add 'MCPToolOperator' to call a known MCP tool without a model (#77984)` |
| [507a75cecf](https://github.com/apache/airflow/commit/507a75cecfbd934993d83cb68563a789d594456a) | 2026-12-02 | `Stop reading a DOCX at a document-wide limit in 'DocumentLoaderOperator' (#77478)` |
| [124d7c99a1](https://github.com/apache/airflow/commit/124d7c99a1f9d80e525f4ef7d3aa65c60bf7af92) | 2026-12-02 | `Make the Google ADK framework guide cover the toolset adapter on its own (#77836)` |
| [ca3d720256](https://github.com/apache/airflow/commit/ca3d7202560b97b725ae79c34b654d66edad1212) | 2026-12-02 | `Rewrite the Common AI Modal backend page as a setup and usage guide (#77838)` |
| [d79abe6785](https://github.com/apache/airflow/commit/d79abe67859dbbfd1b39e35a49d6d5703c5c7280) | 2026-12-01 | `Support Modal OAuth client credentials on the modal connection (#77829)` |
| [8edc9c1136](https://github.com/apache/airflow/commit/8edc9c1136b81ea3d1ea78050307bc5c8338e9a4) | 2026-12-01 | `Rewrite the Common AI 'OpenSandbox' backend page as a setup and usage guide (#77832)` |
| [0443cc4d75](https://github.com/apache/airflow/commit/0443cc4d75fd769a79bdc4eeb5cb5b7f04210bc4) | 2026-12-01 | `Return structured column metadata from 'DataFusionEngine.get_schema()' (#73466)` |
| [1f1f8045b6](https://github.com/apache/airflow/commit/1f1f8045b67e12dc4b87347576809fbe91668406) | 2026-12-01 | `Keep the supported services Toolsets table to the links provider metadata lists (#77893)` |
| [ac824e59cd](https://github.com/apache/airflow/commit/ac824e59cd625c8c9b7294f45431e006300daa1f) | 2026-12-01 | `Fix the common.ai Toolsets table test failing on main (#77894)` |
| [915972ac09](https://github.com/apache/airflow/commit/915972ac09515a66e87aac3fd3fae83091cea44f) | 2026-12-01 | `Give Common AI sandboxes their own docs section and a shorter overview (#77828)` |
| [0b94904386](https://github.com/apache/airflow/commit/0b94904386c0eda99f0a0c7fb52ffff7677f2bb4) | 2026-11-28 | `Turn on durable execution by default for agent tasks that can retry (#76917)` |
| [3a75f6c496](https://github.com/apache/airflow/commit/3a75f6c496a54d722ea105f77df2f57c50b4a4ea) | 2026-11-28 | `Share error-detail and stream-close helpers across common.ai adapters (#77681)` |
| [d68b87f15a](https://github.com/apache/airflow/commit/d68b87f15a4db305dcafa19b01cb6a408aaa6d66) | 2026-11-27 | `Prevent duplicate durable agent calls after storage read failures (#76381)` |
| [3958ef4913](https://github.com/apache/airflow/commit/3958ef4913a16e8a2d85ec33564bae744f1a35aa) | 2026-11-27 | `Let common.ai load an LM Studio model before a task runs (#76802)` |
| [cc9ecd1a96](https://github.com/apache/airflow/commit/cc9ecd1a96cf515f4f8f5712507e0f43055fd402) | 2026-11-25 | `Fix a second 'run_durably_sync' call in a task failing with "Event loop is closed" (#77384)` |
| [c99a11e530](https://github.com/apache/airflow/commit/c99a11e5306d66d40d1a67d5365ef1172f3ab4ec) | 2026-11-25 | `Resolve HITL review XComs through the configured XCom backend (#77198)` |
| [d85450b3b9](https://github.com/apache/airflow/commit/d85450b3b9482b7328b26f6ae0a5bee2bec6457a) | 2026-11-25 | `Add Databricks Model Serving as a common.ai model provider (#76797)` |
| [8c6adb23be](https://github.com/apache/airflow/commit/8c6adb23bec3fe8e46233d447c44e2f9c1c9aefc) | 2026-11-24 | `Keep durable replay across edits to a fallback chain (#76801)` |
| [e76ea94dbc](https://github.com/apache/airflow/commit/e76ea94dbc9f274346d153e5347a795e70a54c11) | 2026-11-23 | `Build OpenAI Agents SDK example clients with 'OpenAIHook' (#77071)` |
| [c74edfd492](https://github.com/apache/airflow/commit/c74edfd49292646285d7051e262726008c7bc5dc) | 2026-11-21 | `Run '@task.llm_batch' OpenAI batches through pydantic-ai (#76975)` |
| [87ce5cf5b0](https://github.com/apache/airflow/commit/87ce5cf5b0907fc1e4225d00a8aa1e8a815ebe4f) | 2026-11-20 | `Update deprecated default models in openai and 'common.ai' providers (#77266)` |
| [481144e4a2](https://github.com/apache/airflow/commit/481144e4a2928d91c9776f94179d39d57c0207ab) | 2026-11-19 | `Move '@task.llm_batch' onto pydantic-ai's batch API and add Gemini (#76974)` |
| [0529b44813](https://github.com/apache/airflow/commit/0529b448139a26806723226bd592ecaa99efb4b3) | 2026-11-19 | `Normalize the RST license header shape and enforce it in prek (#75838)` |
| [c82b0f3bc7](https://github.com/apache/airflow/commit/c82b0f3bc7a27d1e40548229de3f234b665a2f76) | 2026-11-19 | `Update provider docs for task state discard on clear (#76968)` |
| [36193e11fa](https://github.com/apache/airflow/commit/36193e11fa332b2fbc52332483d9d087beb284d4) | 2026-11-19 | `Add an OpenAI Codex adapter that lets Codex call common.ai toolsets (#76000)` |
| [eca7ad467f](https://github.com/apache/airflow/commit/eca7ad467f02c804c9832ddc05cc884bb937fb76) | 2026-11-18 | `Include tables when 'DocumentLoaderOperator' parses DOCX files (#73926)` |

## 1.2.0

Latest change: 2026-11-18

| Commit | Committed | Subject |
|---|---|---|
| [950c680f14](https://github.com/apache/airflow/commit/950c680f14b4891b462cbbe4ab83be3eac5cc8ca) | 2026-11-18 | `Prepare providers release 2026-11-18 (#77245)` |
| [5a0a26f90e](https://github.com/apache/airflow/commit/5a0a26f90ea24be037e5d5b779e46752dd9853d2) | 2026-11-18 | `Show common.ai retry policies why each fallback connection failed (#76999)` |
| [35eedb3749](https://github.com/apache/airflow/commit/35eedb3749bb54047b1a5a329126a5104f8a7bef) | 2026-11-17 | `Let SQLToolset agents see table comments and search large schemas (#76799)` |
| [4c20f4ca48](https://github.com/apache/airflow/commit/4c20f4ca486ffdec906d6ace3ac11924164e3f9a) | 2026-11-14 | `Park HITL reviews between rounds and let durable agent tasks use them (#76916)` |
| [f15847e886](https://github.com/apache/airflow/commit/f15847e8869d67e731c76ef6c208a18b0cd57d7c) | 2026-11-14 | `Let durable agent tasks pause for tool approval (#76882)` |
| [6c2e7b3646](https://github.com/apache/airflow/commit/6c2e7b3646062af0c72528869a211274a775e8c3) | 2026-11-12 | `Fail the attempt when 'SQLToolset' cannot reach its database (#76783)` |
| [0a65e22520](https://github.com/apache/airflow/commit/0a65e2252073b3fdcb613d1b6ec3ae11cabbaaee) | 2026-11-12 | `Let durable agent tasks use toolsets without an id (#76877)` |
| [02fb985e3c](https://github.com/apache/airflow/commit/02fb985e3c104e79a2a3c2c6ba6106160a8b87d3) | 2026-11-12 | `Let durable agent tasks run chosen tools on every attempt instead of replaying them (#76864)` |
| [36230cf39e](https://github.com/apache/airflow/commit/36230cf39e9494b1e6d1a629d8f03d7db59b5b93) | 2026-11-12 | `Reduce task state store calls made by durable agent tasks (#76863)` |
| [992321d1cd](https://github.com/apache/airflow/commit/992321d1cd28c5f29d22121c066f8374a67c977d) | 2026-11-12 | `Fix durable agent retries replaying the same failing tool call on every attempt (#76862)` |
| [2448be4008](https://github.com/apache/airflow/commit/2448be40082ffbb14bcc3a10db42e9cd743a087e) | 2026-11-12 | `Make common.ai tool_prefix and output_type signatures consistent (#74695)` |
| [4a059ea539](https://github.com/apache/airflow/commit/4a059ea539bd0d6558fdb0a97d699ed0eae2feda) | 2026-11-11 | `Stop ObjectStorage journal write failures from failing durable tasks (#75916)` |
| [602ec1005a](https://github.com/apache/airflow/commit/602ec1005a7af892b05721266e31ac7568e040df) | 2026-11-11 | `Pause an OpenAI Agents SDK durable run for tool approval in Required Actions (#76786)` |
| [1a85102bc6](https://github.com/apache/airflow/commit/1a85102bc6d6a7283f5dc71dbec07c4dc86ed0b7) | 2026-11-11 | `Accept '.filtered()', '.prefixed()' and '.renamed()' toolsets in the agent framework adapters (#76752)` |
| [bf9e64f9e6](https://github.com/apache/airflow/commit/bf9e64f9e608f0d0376c0347adad57f61e4b9f76) | 2026-11-11 | `Fail the task when an OpenAI Agents SDK durable run stops for tool approval (#76785)` |
| [3c254dbc58](https://github.com/apache/airflow/commit/3c254dbc58b629b5065748a9a2c13b0a694e6706) | 2026-11-11 | `Fix durable agent tasks failing when a tool returns bytes (#76861)` |
| [5081d2810f](https://github.com/apache/airflow/commit/5081d2810f7d639fc28a9a445fdabcf8815922c6) | 2026-11-11 | `Correct what clearing a durable agent task replays in common.ai docs (#76860)` |
| [5e2e1417f2](https://github.com/apache/airflow/commit/5e2e1417f22076986ae680a597d3209ac214d923) | 2026-11-11 | `Count replayed tool errors against the retry limit in OpenAI Agents durable runs (#76790)` |
| [6b68dacdab](https://github.com/apache/airflow/commit/6b68dacdab3adbde4ea51d905bba3a603c099481) | 2026-11-11 | `Correct sbx swap guidance in Common AI sandbox docs (#76879)` |
| [aac29ec1bb](https://github.com/apache/airflow/commit/aac29ec1bbbce26651bad4c193399fab925e66b7) | 2026-11-10 | `Split the Common AI sandbox backends page into one page per backend (#76853)` |
| [76a27275c7](https://github.com/apache/airflow/commit/76a27275c7ab8676c673a76e69313febc6a9e91f) | 2026-11-10 | `[main] Upgrade important CI environment (#76334)` |
| [dfe9cc6ef3](https://github.com/apache/airflow/commit/dfe9cc6ef3c1ab508ae06e7e945d62d810ab23df) | 2026-11-10 | `Add Ollama model readiness check to PydanticAIHook (#75369)` |
| [d26160dbf3](https://github.com/apache/airflow/commit/d26160dbf39474687378a7906586a78253fdc5ba) | 2026-11-09 | `Parse HookToolset :param descriptions by indentation (#76701)` |
| [df93716a6b](https://github.com/apache/airflow/commit/df93716a6bcc8834dc1f44ef866ec440b124b1ba) | 2026-11-09 | `Say in the AI Model tab which values are kept in external storage (#76747)` |
| [4726281b5e](https://github.com/apache/airflow/commit/4726281b5ec56c16dbf1064bb3c0ea7c5fdbb726) | 2026-11-09 | `Keep common.ai tripwires and module_loading types working after dependency upgrades (#76715)` |
| [72502d6165](https://github.com/apache/airflow/commit/72502d61652da7b9410e830de4d9b2d867fd7600) | 2026-11-08 | `Keep SQL deep scan on for custom read-only allowed_types (#76688)` |
| [84a2037827](https://github.com/apache/airflow/commit/84a2037827b7da4db45a4899b607fa4b1e4f809e) | 2026-11-08 | `Keep CSV quoting in LLMFileAnalysisOperator sample rows (#76389)` |
| [92fa9b36b0](https://github.com/apache/airflow/commit/92fa9b36b09a4af36c96133e1db47f07d89eba11) | 2026-11-06 | `Fix skill call counts and source links in the AI Model tab (#76541)` |
| [1fe65f5f13](https://github.com/apache/airflow/commit/1fe65f5f13ae060ac799a598e9c446561c0318fb) | 2026-11-05 | `Keep parallel tool results replayable across retries in OpenAI Agents durable runs (#76015)` |
| [c7fcba0106](https://github.com/apache/airflow/commit/c7fcba0106a86bddb81f5d3b1ef209c0f418eda7) | 2026-11-05 | `Stop holding openai below 3 in Airflow's CI image and constraints (#76503)` |
| [020259387b](https://github.com/apache/airflow/commit/020259387b9bd4133ff3492e363196862c400401) | 2026-11-06 | `Support multimodal prompts with enable_hitl_review in AgentOperator (#74389)` |
| [b0581660e4](https://github.com/apache/airflow/commit/b0581660e45a245ea5df149b3452a116984afecb) | 2026-11-05 | `Support fail_on_reject on every LLM approval operator (#74493)` |
| [f82542a453](https://github.com/apache/airflow/commit/f82542a453a63d1b5f5b3fd73f99b2cf7ca9dae4) | 2026-11-05 | `Name the caller's own MCP client and durable setup in Common AI errors (#76495)` |
| [7625b59a85](https://github.com/apache/airflow/commit/7625b59a85e3dc70cf3a5ea28713e0b615f1fbda) | 2026-11-05 | `Key LLM batch and durable Strands state on the task loop iteration (#76201)` |
| [caf26246c1](https://github.com/apache/airflow/commit/caf26246c1c695e9dfecc71ae2c99c7801a3106f) | 2026-11-04 | `Stop pydantic-ai providers that models cannot use from failing the common.ai vendor check (#76312)` |
| [a427286b8d](https://github.com/apache/airflow/commit/a427286b8d2e091da5d7f21285a0ebd9f72784ea) | 2026-11-04 | `Add screenshots and a review loop example to the task loops docs (#76435)` |
| [2aa4ae811d](https://github.com/apache/airflow/commit/2aa4ae811d89ce380028aaec06cecb50a04615ec) | 2026-11-04 | `Rewrite the OpenAI Agents SDK guide to stand on its own (#76340)` |
| [f34cae8fa6](https://github.com/apache/airflow/commit/f34cae8fa6f59903d75f0db4d3a358ce4e4ea6f7) | 2026-11-04 | `Suggest common model providers in the pydanticai connection form (#76053)` |
| [be2829b917](https://github.com/apache/airflow/commit/be2829b9175c167cd759238ca75d9eb88c46ead5) | 2026-11-03 | `Show which skills an agent was offered and used in the AI Model tab (#76309)` |
| [cfbd70b66d](https://github.com/apache/airflow/commit/cfbd70b66d11f5d464eb9c0ba926dd34304e110d) | 2026-11-02 | `[main] Upgrade important CI environment (#76278)` |
| [bbe441e75d](https://github.com/apache/airflow/commit/bbe441e75dca028d632cedf12f80ce5a2fd7efff) | 2026-11-02 | `Render only the returned value in TaskFlow decorators that template it (#76244)` |

## 1.1.0

Latest change: 2026-10-31

| Commit | Committed | Subject |
|---|---|---|
| [77d15dc2c6](https://github.com/apache/airflow/commit/77d15dc2c6263191de48ae52453179256cc3ccd8) | 2026-10-31 | `Prepare Common AI 1.1.0 RC3 for 2026-10-31 (#76169)` |
| [44e8ff3e44](https://github.com/apache/airflow/commit/44e8ff3e44f9d5f911304b306dee36cf0ba38cd7) | 2026-10-31 | `[main] Upgrade important CI environment (#75270)` |
| [fb6534f1db](https://github.com/apache/airflow/commit/fb6534f1db4c57cf34be78c57d07a481d21ff7af) | 2026-10-29 | `Prepare deferred providers RC2 for 2026-10-29 (#75947)` |
| [226de8a191](https://github.com/apache/airflow/commit/226de8a19117856d2ea8587b03692031aa6b7239) | 2026-10-29 | `Publish usage, run id and model name from LLMOperator's subclasses (#75208)` |
| [2c560aad52](https://github.com/apache/airflow/commit/2c560aad523d82a80426b36d30fd906b560599d5) | 2026-10-28 | `Let a generic pydanticai connection set a default model provider (#75909)` |
| [49bdd34d92](https://github.com/apache/airflow/commit/49bdd34d9222182e137f7a30a03e738ff5d8abde) | 2026-10-28 | `Add async aget_conn and acreate_agent to PydanticAIHook (#74150)` |
| [320b0c5d03](https://github.com/apache/airflow/commit/320b0c5d03d66dd4a2dc743bbad776a4eb3852cf) | 2026-10-28 | `Let Claude Agent SDK agent loops use common.ai toolsets through a new AirflowTools adapter (#74026)` |
| [27c7624430](https://github.com/apache/airflow/commit/27c7624430a2555e5edfd6cd7a86fc2f58127d18) | 2026-10-28 | `Support multimodal prompts with require_approval in LLM operators (#74388)` |
| [50065c3ac9](https://github.com/apache/airflow/commit/50065c3ac944841ea8a47a5a10b1361bb9ef2a21) | 2026-10-28 | `Fix flaky OpenShell background-child wrapper test (#75823)` |
| [4c1c1af00d](https://github.com/apache/airflow/commit/4c1c1af00dd7377fded588c57a0ff689e4c8a002) | 2026-10-28 | `Rewrite the Common AI sandbox configuration page around what users set up (#75826)` |
| [dac0a7adc4](https://github.com/apache/airflow/commit/dac0a7adc44ee030d51fb562e6808e1036f8a22a) | 2026-10-26 | `Keep common.ai on anthropic 1.x until pydantic-ai supports anthropic 2 (#75640)` |
| [62e50c5003](https://github.com/apache/airflow/commit/62e50c50030524b5405b4f3a879343c7e8b2d9e0) | 2026-10-26 | `List Meta among common.ai's external services and recognise new pydantic-ai 2.59 providers (#75641)` |
| [c3e00461d0](https://github.com/apache/airflow/commit/c3e00461d06973b0eae03fee203c9eb6a6435d99) | 2026-10-26 | `Make LoggingToolset private and update Experimental notes in common.ai (#74694)` |
| [6e990ea192](https://github.com/apache/airflow/commit/6e990ea1927c71aedb34e842d27a4780049d297f) | 2026-10-26 | `Make common.ai hooks report misconfiguration instead of failing silently (#74451)` |
| [57a4751c96](https://github.com/apache/airflow/commit/57a4751c9678432858662aa3223ff7688c07650f) | 2026-10-24 | `Add an LLM task loop example that stops on a dollar or token budget (#75516)` |
| [5d1c1d4232](https://github.com/apache/airflow/commit/5d1c1d42328d015473a637ba72c0f51d7546066f) | 2026-10-23 | `Load Common AI plugin tabs when the browser reaches Airflow on another origin (#75522)` |
| [e9a89e25eb](https://github.com/apache/airflow/commit/e9a89e25eb0c04d32778d60e83377705d81b979f) | 2026-10-23 | `Fix Common AI's AI Model tab for tasks inside a task loop (#75518)` |
| [a7066062a1](https://github.com/apache/airflow/commit/a7066062a1394829ff04e0b35c84c2c25eb81518) | 2026-10-23 | `Fix pulling 'AgentOperator' output for list, marker and function types (#74729)` |
| [0c43149e1b](https://github.com/apache/airflow/commit/0c43149e1b4cf1e4dc62dda18a117b2369e7d111) | 2026-10-22 | `Bump vite (#75357)` |
| [27b075b948](https://github.com/apache/airflow/commit/27b075b9488793c5e70987b97e12ab8acdd35de9) | 2026-10-21 | `Prepare providers release 2026-10-20 (#75209)` |
| [6ebc8d5e03](https://github.com/apache/airflow/commit/6ebc8d5e0381cb17fd242e9c5a404e39f2609f09) | 2026-10-21 | `Use common.compat mask_secret in MCPHook (#75064)` |
| [fa510cdf1e](https://github.com/apache/airflow/commit/fa510cdf1e8ec8a4253a1a23b8bccf7cdc7ffee2) | 2026-10-21 | `Remove unused mypy suppressions in common providers (#75257)` |
| [a8c55b78f0](https://github.com/apache/airflow/commit/a8c55b78f0e67875906cd5a87b0b158688843cce) | 2026-10-20 | `Number task loop iterations from one instead of zero (#74773)` |
| [0cde487d42](https://github.com/apache/airflow/commit/0cde487d422e86032128d459d3d1a317e3547d47) | 2026-10-21 | `Stop parallel prek hooks racing on __pycache__ cleanup (#73823)` |
| [31bb7edc69](https://github.com/apache/airflow/commit/31bb7edc69c410c9f58918f460a0fdf4a02f9c96) | 2026-10-20 | `Add emit_message_history to record an agent transcript without seeding it (#74811)` |
| [249e5cbcbc](https://github.com/apache/airflow/commit/249e5cbcbc197947eb1bdac74bfd7c427d5503fe) | 2026-10-20 | `Fix Modal contract test importing a private class from its old location (#75188)` |
| [0a4b5d8e49](https://github.com/apache/airflow/commit/0a4b5d8e4957c6c15718cf8c3ae41a27d0975d6b) | 2026-10-20 | `[main] Upgrade important CI environment (#73822)` |
| [48a0f8e22b](https://github.com/apache/airflow/commit/48a0f8e22be2deb6ee2ee41a4e31763d8d0cca6b) | 2026-10-19 | `Push LLMOperator's token usage and cost to XCom (#74355)` |

## 1.0.0

Latest change: 2026-10-18

| Commit | Committed | Subject |
|---|---|---|
| [0266cae0e2](https://github.com/apache/airflow/commit/0266cae0e242234c101fbf3c5ce991a8da96aa21) | 2026-10-18 | `Keep the custom-toolset example's version from changing the PyPI path (#74939)` |
| [c0e61578a8](https://github.com/apache/airflow/commit/c0e61578a827a70c3d5d24ec2584d42a799d1b6c) | 2026-10-18 | `Add the Common AI docs fixes to the 1.0.0 changelog (#74937)` |
| [70363ba55e](https://github.com/apache/airflow/commit/70363ba55e64b7ac3f3d250fe9d1a247faa32562) | 2026-10-18 | `Fix stale Common AI docs and add a guide to writing a toolset (#74904)` |
| [79ce98f110](https://github.com/apache/airflow/commit/79ce98f11016ce2a3e36c51748874c7919bf6e81) | 2026-10-17 | `Prepare ad-hoc providers release 2026-10-17 (#74933)` |
| [4eda1ee76e](https://github.com/apache/airflow/commit/4eda1ee76eab10f09f36a57005b1dd18eb18103c) | 2026-10-17 | `Make Common AI example Dags reach the behaviour they show (#74901)` |
| [db1397a1e8](https://github.com/apache/airflow/commit/db1397a1e89b9636fc8750bade2c38adcb21bedb) | 2026-10-17 | `Reject duplicate durable toolset ids and fail deferred tools with 'UnsupportedToolDeferralError' (#74902)` |
| [0eab1db3d2](https://github.com/apache/airflow/commit/0eab1db3d2b999332d1a4e759e3ff401f18da188) | 2026-10-17 | `Replay an OpenAI Agents SDK agent's completed calls when Airflow retries its task (#74770)` |
| [b1ce1cac7f](https://github.com/apache/airflow/commit/b1ce1cac7f53aae9385637dad8e24ffa159876d4) | 2026-10-17 | `Fix Common AI Model tab not loading on Airflow 3.4 (#74898)` |
| [1f4fe79693](https://github.com/apache/airflow/commit/1f4fe7969334be3592db6509b36a38e4782dcffc) | 2026-10-17 | `Keep the pydantic-ai first-run banner out of Common AI task logs (#74900)` |
| [c7cec687bb](https://github.com/apache/airflow/commit/c7cec687bb6e42f2ed12ed506b4cabf84cff30be) | 2026-10-17 | `Cap 'pydantic-ai-skills' below 2 for the Common AI skills extra (#74899)` |
| [736c349cdc](https://github.com/apache/airflow/commit/736c349cdca4018eb3a1ac787543eb3fa064beda) | 2026-10-16 | `Fingerprint durable agent steps that hold sets or values that are not JSON (#71575)` |
| [53c83b952b](https://github.com/apache/airflow/commit/53c83b952b1dd29c60454a7743942e9ec42a1a93) | 2026-10-15 | `Record OpenAI Agents SDK traces as the Airflow task's OpenTelemetry spans (#74769)` |
| [fc12cb2ca8](https://github.com/apache/airflow/commit/fc12cb2ca8fcdafcdfd83a10bd3a384ca97f0cb3) | 2026-10-15 | `Document progressive tool disclosure for Common AI toolsets (#74736)` |
| [7c2c9226e0](https://github.com/apache/airflow/commit/7c2c9226e0f792947549cf7dd74ba8bd7e43e243) | 2026-10-15 | `Let retry policies reschedule a task without using a retry (#74719)` |
| [5ab698987f](https://github.com/apache/airflow/commit/5ab698987f91e1f3be89faa2238b910c404241bb) | 2026-10-15 | `Allow durable agent execution with a 'CodeMode' capability (#74735)` |
| [c65451f539](https://github.com/apache/airflow/commit/c65451f5397fd0c37248147f4708eddd205aac2e) | 2026-10-15 | `Walk through the reviewer's side of Common AI approval gates (#74737)` |
| [04572ba950](https://github.com/apache/airflow/commit/04572ba95006c12012e48c96c9973356d352092a) | 2026-10-15 | `Run the OpenAI Agents adapter tests in the agent framework CI job (#74768)` |
| [868d791a17](https://github.com/apache/airflow/commit/868d791a17c9c6d252732ffccb36bc1b1f70d697) | 2026-10-15 | `Add an OpenAI Agents SDK adapter for 'common.ai' toolsets (#74767)` |
| [4e8ab38306](https://github.com/apache/airflow/commit/4e8ab38306f2bec5262e2da465224d4635deb287) | 2026-10-15 | `Fix HookToolset calls to hook methods that take a datetime (#74759)` |
| [fa7c5899a9](https://github.com/apache/airflow/commit/fa7c5899a9936441180c29912b65aed9d008fbdd) | 2026-10-15 | `Let LLMBatchOperator request_params be templated (#74751)` |
| [dd7e8ab832](https://github.com/apache/airflow/commit/dd7e8ab83212483c087ef3bd039ae6b97388a99c) | 2026-10-14 | `Fail the task when a reviewed output no longer matches 'output_type' (#74473)` |
| [7f733c87ab](https://github.com/apache/airflow/commit/7f733c87abf9751771be753bafff82dbae756c08) | 2026-10-14 | `Prepare ad-hoc providers release 2026-10-14 (#74733)` |
| [0b7aed6491](https://github.com/apache/airflow/commit/0b7aed6491dd3b96476bb0145a2054ce89db8945) | 2026-10-14 | `Add a feature map to the Common AI docs (#74723)` |
| [bcbb825e19](https://github.com/apache/airflow/commit/bcbb825e19967f86ab850d13fe0020f3bb1013bb) | 2026-10-14 | `Stop rejecting valid non-ASCII Anthropic batches as too large (#74662)` |
| [3259e8960f](https://github.com/apache/airflow/commit/3259e8960f8e7a0a4b257fad3b6e321c2a1fffbf) | 2026-10-14 | `Mask tool output from every capability in Common AI agents (#73993)` |
| [7993ee1995](https://github.com/apache/airflow/commit/7993ee19955bc8f71aa23a4b22b86c5913025b32) | 2026-10-14 | `Remove 'agent_params' from LLM operators so they cannot run tools (#74721)` |
| [190befa57c](https://github.com/apache/airflow/commit/190befa57c106a62a8101f240a0ebd3e2429f336) | 2026-10-14 | `Ask the model again when a durable agent's retry would replay its rejected answers (#74720)` |
| [64c207d56f](https://github.com/apache/airflow/commit/64c207d56f833225381c0df63ef42f0b06be2427) | 2026-10-14 | `Document how common.ai agent tasks recover from provider and worker failures (#74708)` |
| [98391ff597](https://github.com/apache/airflow/commit/98391ff597b37d27e8dca26a6e4965c7410b0eb1) | 2026-10-14 | `Add 'OpenShell' backend for sandbox tools (#73961)` |
| [dd607da5ab](https://github.com/apache/airflow/commit/dd607da5ab32b0cfda55f8c508788fba1a4a0924) | 2026-10-14 | `Add Anthropic tool runner adapter for 'common.ai' toolsets (#73962)` |
| [de856e4aa4](https://github.com/apache/airflow/commit/de856e4aa449fd3e13db117c54ad0a395f95385c) | 2026-10-14 | `Fix the common.ai message_history trimming example and link the memory page (#74706)` |
| [350761ce77](https://github.com/apache/airflow/commit/350761ce775626f06ce2ae866fc0a7f78ffde692) | 2026-10-14 | `Mark decision_policy experimental on the decision models page and finish the ClassifierRetryPolicy stability row (#74713)` |
| [a1c3755a23](https://github.com/apache/airflow/commit/a1c3755a23d6f30f98795486929543b1d0a347be) | 2026-10-14 | `Graduate ClassifierRetryPolicy to stable in Common AI (#74707)` |
| [2002ba522e](https://github.com/apache/airflow/commit/2002ba522e69c122ccd06d145e38cc3559cdaae2) | 2026-10-14 | `Graduate durable agent execution to stable in Common AI (#74704)` |
| [bbcf4d58de](https://github.com/apache/airflow/commit/bbcf4d58dea9a8d4d0b3610396986ac0030d4204) | 2026-10-14 | `Move Common AI provider from incubation to production lifecycle (#74705)` |
| [c245439c5a](https://github.com/apache/airflow/commit/c245439c5aa978870372863fd27823265918bfab) | 2026-10-14 | `Add an example of a decision model approving an agent's tool calls (#74697)` |
| [2bf8c2e605](https://github.com/apache/airflow/commit/2bf8c2e6053db6addb2b08bc12b95d94e5349c41) | 2026-10-14 | `Let an agent ask for tool approval in more than one step (#74686)` |
| [2f62550383](https://github.com/apache/airflow/commit/2f62550383a1cbd076806c286ddbd696b01bbbcb) | 2026-10-14 | `Add a Why Common AI page comparing the provider with a plain task (#74685)` |
| [d6bb744aea](https://github.com/apache/airflow/commit/d6bb744aea1ac9c1f5f43067bb62bbadaf148c6f) | 2026-10-14 | `Validate the connection type in PydanticAIHook.get_hook (#74626)` |
| [3a23d4429e](https://github.com/apache/airflow/commit/3a23d4429e554a8fc124de335667e7dd29b28ba6) | 2026-10-14 | `Clarify what common.ai message_history does and does not cover (#74625)` |
| [2212818399](https://github.com/apache/airflow/commit/2212818399e64334fd004812a7d1211c8d213330) | 2026-10-14 | `Graduate Common AI features to stable ahead of 1.0 (#74679)` |
| [68a4c3177f](https://github.com/apache/airflow/commit/68a4c3177f94738508aade194256753ed5157e87) | 2026-10-14 | `Add AirflowDurability capability for durable agent replay across task retries (#74385)` |
| [96da58058e](https://github.com/apache/airflow/commit/96da58058efd9648401722458d90e8b8a8aa4a95) | 2026-10-14 | `Add Islo backend for sandbox tools (#71672)` |
| [75455fda1b](https://github.com/apache/airflow/commit/75455fda1ba819f778c0a2004a802a0b8e3c5ad1) | 2026-10-14 | `Explain why common.ai is built on Pydantic AI (#74680)` |
| [09b4b6307f](https://github.com/apache/airflow/commit/09b4b6307fc4325b5587326659abf4a22ac6fcaa) | 2026-10-14 | `Document agent memory across Dag runs for 'common.ai' (#74681)` |
| [c5c2f194b5](https://github.com/apache/airflow/commit/c5c2f194b574df45125b286c99daace57986333f) | 2026-10-14 | `Add Boat backend for sandbox tools (#71725)` |
| [06c7f338f9](https://github.com/apache/airflow/commit/06c7f338f95a2d846910d9de8564f173f125c9fa) | 2026-10-14 | `Decode base64 for bytes-typed 'HookToolset' parameters (#70433)` |
| [eee6e2a4a5](https://github.com/apache/airflow/commit/eee6e2a4a5005dad21f5422a9c26f83c33ab2a0a) | 2026-10-14 | `Resume Strands agents from their last checkpoint when a task retries (#74404)` |
| [dac956c667](https://github.com/apache/airflow/commit/dac956c667c36ebb38f028c34288cf6c32e09fe1) | 2026-10-14 | `Document hosted OpenAI-compatible services for common.ai (#74620)` |
| [d8efc66ea7](https://github.com/apache/airflow/commit/d8efc66ea76efac8a70725bc9eedea2e4001a093) | 2026-10-14 | `Add a Model tab to the task-instance page for 'common.ai' (#74334)` |
| [304607f94b](https://github.com/apache/airflow/commit/304607f94bbe90e74befe0bad8d0a339238fc172) | 2026-10-13 | `Require dns+nft egress mode for 'OpenSandbox' network policies (#74504)` |
| [194e0ea4c9](https://github.com/apache/airflow/commit/194e0ea4c9890a7eed1b6df19eb72159f3e44841) | 2026-10-12 | `Add a generated supported services page for the common.ai provider (#72939)` |
| [1806c28c36](https://github.com/apache/airflow/commit/1806c28c36ff47662809c7895f58fac533caef75) | 2026-10-12 | `Fix agent HITL review for list, marker and function output types (#74537)` |
| [1530df852b](https://github.com/apache/airflow/commit/1530df852ba964a20de939933f1e3ae7b42b9fb0) | 2026-10-12 | `Rename 'HookToolset' 'tool_name_prefix' to 'tool_prefix' (#74447)` |
| [c96984baf4](https://github.com/apache/airflow/commit/c96984baf44f865177cf182c9a193495f8e868c4) | 2026-10-12 | `Add sqlglot drift tripwires for common.ai read-only SQL validation (#74487)` |
| [06e7e284e3](https://github.com/apache/airflow/commit/06e7e284e323fd8e7787b54e62aa38db3e236db3) | 2026-10-12 | `Log capability tool calls in AgentOperator (#72202)` |
| [78d31882a0](https://github.com/apache/airflow/commit/78d31882a081f004902c082efee1883f1c195f0d) | 2026-10-12 | `Test that deferred capability ids stay out of Common AI durable fingerprints (#74423)` |
| [ed572aff10](https://github.com/apache/airflow/commit/ed572aff1069e55a5c1928d6672a3434b8ed6487) | 2026-10-11 | `Bound LLM operator usage_limits across task retries (#74396)` |
| [feafb6c5ee](https://github.com/apache/airflow/commit/feafb6c5ee1b23d57cddeb8fafe094490f1a3c5e) | 2026-10-10 | `Let the HITL review plugin address one loop pass or mapped slot (#74351)` |
| [0bae39f488](https://github.com/apache/airflow/commit/0bae39f4884bfd5b7434c0ece438860aa438999d) | 2026-10-10 | `Document that 'SQLToolset' does not check functions without 'allowed_tables' (#74444)` |
| [65a83820fe](https://github.com/apache/airflow/commit/65a83820fefdf693153c2f1016af4daa6c1fbe61) | 2026-10-10 | `Let SandboxToolset be deep-copied again (#74525)` |
| [7f945b45d0](https://github.com/apache/airflow/commit/7f945b45d0798f1599083b8e8db785835cc28d3d) | 2026-10-09 | `Make 'SQLToolset' 'check_query' follow 'allow_writes' like 'query' (#74448)` |
| [7811cbacf5](https://github.com/apache/airflow/commit/7811cbacf5ab5227450c80bf2bd982c3c41eb371) | 2026-10-09 | `Reject unsupported output_type and bound HITL XCom pull retries (#74450)` |
| [386c0ba69e](https://github.com/apache/airflow/commit/386c0ba69eb274e041513f6e58cfa39ba95b6dff) | 2026-10-09 | `Export 'DataFusionToolset', 'AgentSkillsToolset' and 'LoggingToolset'… (#74449)` |
| [42dfb20b81](https://github.com/apache/airflow/commit/42dfb20b81288b4aac802c4040ac307bd4877575) | 2026-10-09 | `Assert on structured log events in common.ai tests (#74443)` |
| [d7c60857bc](https://github.com/apache/airflow/commit/d7c60857bc01723f48be01c44cfffed8d98c65a3) | 2026-10-08 | `Expose the resolved LLM model name on a dedicated XCom key (#74272)` |
| [57ad5d3053](https://github.com/apache/airflow/commit/57ad5d30539877d313e6b915f689fb288ef5079e) | 2026-10-08 | `Prepare providers release 2026-10-06 (#74429)` |
| [a0e9d68b98](https://github.com/apache/airflow/commit/a0e9d68b98aa98c5269913034fedbf1cea22b160) | 2026-10-08 | `Fix common.ai managed agent failover when an identity cannot resolve (#72786)` |
| [4ef67b4e0c](https://github.com/apache/airflow/commit/4ef67b4e0c686ce713721a2fb4988f3c0b9b19a1) | 2026-10-07 | `Tell the model a pinned hook argument is fixed for every allowed method (#74380)` |
| [9f241d4233](https://github.com/apache/airflow/commit/9f241d4233248ee85a0f5588965114fac7539a1b) | 2026-10-07 | `Add toolset overview and MCP tool filtering example to 'common.ai' docs (#74378)` |
| [ef495f35a3](https://github.com/apache/airflow/commit/ef495f35a30fbc62d9b71bfbb5468d0dd9092a76) | 2026-10-07 | `Add 'max_retries' to 'AgentSkillsToolset' (#74381)` |
| [07bed4fde8](https://github.com/apache/airflow/commit/07bed4fde809386b40b37941008253230af1c65b) | 2026-10-07 | `Link registry modules to the guide section that documents them (#71477)` |
| [72d612c357](https://github.com/apache/airflow/commit/72d612c357dfeb73108713cba6f2afc4d07a18d6) | 2026-10-07 | `Add restricted-agent examples to common.ai toolset guides (#74379)` |
| [cdcbf12a3f](https://github.com/apache/airflow/commit/cdcbf12a3f10b171053d88d5130caedfd184a215) | 2026-10-07 | `Support PAT and key-pair auth in the Snowflake Cortex Agent hook (#73932)` |
| [f3a4f59520](https://github.com/apache/airflow/commit/f3a4f59520c253f07e78b6a08a73393c6bc49ce5) | 2026-10-06 | `Update provider READMEs for the Python 3.11 baseline (#74158)` |
| [3e0ed979c1](https://github.com/apache/airflow/commit/3e0ed979c1c613620758ea334fdbcd9485c94022) | 2026-10-06 | `Require Python 3.11 in all distributions (#74157)` |
| [0b7c7f2e19](https://github.com/apache/airflow/commit/0b7c7f2e19828a1db7799d4d30504555989b6425) | 2026-10-06 | `Apply ruff Python 3.11 fixes to providers (#74155)` |
| [199b0a8552](https://github.com/apache/airflow/commit/199b0a8552716360ff43782fca4ed19e1735a94c) | 2026-10-06 | `Remove Python 3.10 compatibility shims (#74153)` |
| [cd947e3680](https://github.com/apache/airflow/commit/cd947e3680af93ad42ed9aca745f6f1e0b2f3b68) | 2026-10-06 | `Remove provider tests that restate 'template_fields' and other class constants (#74359)` |
| [87be002687](https://github.com/apache/airflow/commit/87be0026872360ed8619ce94f359677634364299) | 2026-10-06 | `Keep retried task attempts and their data under the attempt UUID (#74222)` |
| [0609550c02](https://github.com/apache/airflow/commit/0609550c0221a087109abece8f5c1e2c7bdd6290) | 2026-10-06 | `Lead the 'common.ai' sandbox docs with when to use it and where each piece runs (#74297)` |
| [14960cf462](https://github.com/apache/airflow/commit/14960cf4624a030310062e96af2e751b64ebc1e9) | 2026-10-06 | `Add AIP-85 to the AIP progress tracker registry (#74304)` |
| [246e3b231c](https://github.com/apache/airflow/commit/246e3b231c988bd3cc7466350e8e0f7eb3f75b9d) | 2026-10-06 | `Add 'include_traceback' to model-backed retry policies (#74308)` |
| [ac147d07ff](https://github.com/apache/airflow/commit/ac147d07ffe3f1d390a2fbc062be80000d39e480) | 2026-10-06 | `Remove 'code_mode' from 'AgentOperator' in favor of the 'CodeMode' capability (#74312)` |
| [e25f413ff6](https://github.com/apache/airflow/commit/e25f413ff61440c0abae1080f8ed733ab8c9fb92) | 2026-10-06 | `Let the Modal sandbox backend read credentials from a modal connection (#74302)` |
| [dcc9ce6246](https://github.com/apache/airflow/commit/dcc9ce6246f49a028eca964b5ec791b9ca99f892) | 2026-10-06 | `Fix Common AI durable retries not replaying tools from a capability without an id (#74314)` |
| [77b21f34c0](https://github.com/apache/airflow/commit/77b21f34c05f7a8b17c43827327c912605d144cd) | 2026-10-06 | `Fix Common AI durable retries and tool-approval resumes on pydantic-ai 2.50+ (#74313)` |
| [af61379fc1](https://github.com/apache/airflow/commit/af61379fc140b71378d2bff269de20748e6bdb2d) | 2026-10-06 | `Include prompt cache token counts in AgentOperator's usage XCom (#74277)` |
| [31b774803c](https://github.com/apache/airflow/commit/31b774803cec59dff0ea68820f989ad84c8b48a2) | 2026-10-06 | `Correct usage_limits=None docstring on AgentOperator and LLMOperator (#74307)` |
| [758ebbd35f](https://github.com/apache/airflow/commit/758ebbd35f4ad963d29058a326c719626d9f6000) | 2026-10-05 | `Document decision models served over the System One API in common.ai (#74266)` |
| [5487c080be](https://github.com/apache/airflow/commit/5487c080bea96f229b13f24eba49ce56bc560caa) | 2026-10-05 | `Add Azure Blob Storage support to the DataFusion object storage layer (#73374)` |
| [c19faf0c5a](https://github.com/apache/airflow/commit/c19faf0c5aeb56f280533a2695d59dffa8a34085) | 2026-10-01 | `Render the HITL review workflow as a Mermaid diagram (#74024)` |
| [e4d397f021](https://github.com/apache/airflow/commit/e4d397f021e1ed571a0464f06afcab4ab1c9d122) | 2026-10-02 | `Bound get_schema results for very wide tables in the SQL toolsets (#74017)` |
| [f0cde67182](https://github.com/apache/airflow/commit/f0cde671827a4b8f19aaf3d7db41503f05882351) | 2026-10-01 | `Use "Airflow versions" in user-facing docs, not "cores" (#74045)` |
| [8f3e8466c6](https://github.com/apache/airflow/commit/8f3e8466c67c0d4bf5db4bdbb99fdce50f436e4f) | 2026-10-01 | `Support Airflow 2.11 in the Common AI provider (#73991)` |
| [27cd88ca74](https://github.com/apache/airflow/commit/27cd88ca74c6d58c874870586b8a03ac6bdfa8b4) | 2026-10-01 | `Cache repeated agent prompts by default in AgentOperator (#73994)` |
| [e9c552cc82](https://github.com/apache/airflow/commit/e9c552cc82722679fa6c76545d0482d1cc62e401) | 2026-10-01 | `Add a vendor-neutral managed-agent hook contract to Common AI (#73532)` |
| [4d304d0876](https://github.com/apache/airflow/commit/4d304d0876cbe7d615502d5c90575a24b9fb95e4) | 2026-10-01 | `Export files an agent built in a sandbox to object storage (#73990)` |
| [35633455ed](https://github.com/apache/airflow/commit/35633455ed746655242ad1adcc59fbd6d097c35f) | 2026-10-01 | `Add first-class 'capabilities' to Common AI 'AgentOperator' (#73984)` |
| [d886882ac1](https://github.com/apache/airflow/commit/d886882ac14eed7674ca456038ec6d01efa059c0) | 2026-10-01 | `Let Common AI toolsets use the agent's tool retry budget (#73957)` |
| [a8e95debbc](https://github.com/apache/airflow/commit/a8e95debbc6cce2f2437d88daa529e3cd99d99bb) | 2026-09-30 | `Fix flaky AgentOperator durable usage budget tests (#73996)` |
| [ede78e095b](https://github.com/apache/airflow/commit/ede78e095b6dd72a2db707606ab5c927c4f828c8) | 2026-09-30 | `Add embedding kwargs to common AI hooks and operators (#72002)` |
| [7938c0dbb6](https://github.com/apache/airflow/commit/7938c0dbb65a7c83df04ed027bf33eb4a0ba250f) | 2026-09-30 | `Make 'execute_tool' the public method 'AirflowToolset' subclasses implement (#73938)` |
| [d4ba567a39](https://github.com/apache/airflow/commit/d4ba567a390b929391f9100fb9b042132a1848f4) | 2026-09-30 | `Tell the model how many rows a Parquet or Avro file holds (#73925)` |
| [2eb11c14b8](https://github.com/apache/airflow/commit/2eb11c14b853c0f73bc5f24d34a78d28d123a951) | 2026-09-30 | `Document running your own Pydantic AI agent, and sandboxes in other frameworks (#73902)` |
| [40ed903b6d](https://github.com/apache/airflow/commit/40ed903b6d6ffa8d3074744d10bc6f8b0bf248bf) | 2026-09-30 | `Count and trace tool calls made by native agent frameworks (#73901)` |
| [35507e99a6](https://github.com/apache/airflow/commit/35507e99a6ef7593cd1c2ad704fd1551176a39c2) | 2026-09-30 | `Let HookToolset pin arguments the model must not choose (#73900)` |
| [e46d193861](https://github.com/apache/airflow/commit/e46d19386190b201bdfa166907226406956fb3cc) | 2026-09-30 | `Add 'ObjectStorageToolset' for reading files on object storage (#73899)` |
| [2b806f949b](https://github.com/apache/airflow/commit/2b806f949b0957f218c6e12d5e4214c5880cae74) | 2026-09-30 | `Rework common.ai Strands support into a plugin and add Google ADK (#73898)` |
| [023f859e5a](https://github.com/apache/airflow/commit/023f859e5a60fabfc98594ecfbada2656d8123fe) | 2026-09-30 | `Mask secrets in tool results before they reach the model (#73897)` |
| [bfa2fe02fc](https://github.com/apache/airflow/commit/bfa2fe02fc1754774ed53c75332c7fdb3ed0780f) | 2026-09-30 | `Account for AgentOperator spend on failed runs and across retries (#73706)` |
| [73b07c5aed](https://github.com/apache/airflow/commit/73b07c5aedbf6e5e0b78aabc290bca9b1965d77f) | 2026-09-30 | `Name the tools a durable agent retry will run again (#73873)` |
| [029cdf8f6c](https://github.com/apache/airflow/commit/029cdf8f6cce2a1a2729706aaf0b87924c92c66f) | 2026-09-29 | `Return an approved agent answer as 'output_type' after human review (#73904)` |
| [647add72af](https://github.com/apache/airflow/commit/647add72afe204e0411d97c2fa121f1596012382) | 2026-09-29 | `Mark experimental 'common.ai' features ahead of 1.0 (#73896)` |
| [8b3d4d315f](https://github.com/apache/airflow/commit/8b3d4d315faafc7c4a22ab3dc208128c67b3b868) | 2026-09-29 | `Surface the retry policy decision on task instances page (#73030)` |
| [84f7515812](https://github.com/apache/airflow/commit/84f751581201739bfaa504854200c7807359b5d8) | 2026-09-28 | `Require 'common.sql' 2.2.0 for common.ai's SQL extras (#73867)` |
| [ae1e838506](https://github.com/apache/airflow/commit/ae1e8385060e2e8b95042427091a5bd34e3fb37e) | 2026-09-28 | `Let the sandbox toolset attach to a sandbox another task provisioned (#73559)` |
| [ce614baf9b](https://github.com/apache/airflow/commit/ce614baf9b04d011b09787e1b1aa015aa2f31d6f) | 2026-09-28 | `Add Strands Agents support for 'common.ai' toolsets (#73587)` |
| [ad3e67fccd](https://github.com/apache/airflow/commit/ad3e67fccd2396f93503ca6f9920da494f7528cb) | 2026-09-28 | `Add Modal provider with 'ModalHook' and connection type (#73418)` |
| [c8ca02e415](https://github.com/apache/airflow/commit/c8ca02e41586064b010a5f5f8b612169c8ddd157) | 2026-09-28 | `Update changelog to clarify new LLMBranchOperator "branches" feature (#73850)` |
| [0566d6cd5e](https://github.com/apache/airflow/commit/0566d6cd5efe0e317de1c113142cd4e5b6e2a8c8) | 2026-09-28 | `Add OpenSandbox backend for sandbox tools (#71676)` |
| [873bd644b5](https://github.com/apache/airflow/commit/873bd644b518b71fda452f244d95ce486dcf5d20) | 2026-09-28 | `Let a person approve an agent's tool calls before they run (#73586)` |
| [7eac9ac7c1](https://github.com/apache/airflow/commit/7eac9ac7c1b82de23b3843424dfea934ac2dbf61) | 2026-09-28 | `Add connections and agent-security entries to the common.ai sidebar (#73837)` |
| [22ebb0943f](https://github.com/apache/airflow/commit/22ebb0943f7c9f4aaf7c8cf36b5a7d020b4e4874) | 2026-09-27 | `[main] Upgrade important CI environment (#73629)` |
| [7722b1b2e0](https://github.com/apache/airflow/commit/7722b1b2e033c09a3994ed252e5e6beabd383876) | 2026-09-24 | `Stop 'DataFusionToolset' from materializing full results for a capped query (#73384)` |
| [61d99c0374](https://github.com/apache/airflow/commit/61d99c0374e77cefdc8f4bad495cb5d6c0bfc43b) | 2026-09-24 | `Fix mypy error in common.ai decision helper with pydantic-ai 2.46 (#73652)` |
| [f14bed9b85](https://github.com/apache/airflow/commit/f14bed9b8523c415420e68c7d6f6daa25c56a7ff) | 2026-09-24 | `Persist 'retry_reason' not just for retries but even when a task fails (#73027)` |

## 0.10.0

Latest change: 2026-09-24

| Commit | Committed | Subject |
|---|---|---|
| [a99354726c](https://github.com/apache/airflow/commit/a99354726cec44718391a6b42172462f6c72046d) | 2026-09-24 | `Prepare providers release 2026-09-22 (#73506)` |
| [389b4e1751](https://github.com/apache/airflow/commit/389b4e1751f32e32c6a40356c7d3e41893b7798a) | 2026-09-23 | `Allow templated connection IDs in agent toolsets (#73578)` |
| [172a3e6b8c](https://github.com/apache/airflow/commit/172a3e6b8cbfa331d1e9c5255d118c941775d508) | 2026-09-23 | `Revert "[main] Upgrade important CI environment (#73308)" (#73621)` |
| [ecfa20322b](https://github.com/apache/airflow/commit/ecfa20322b892c5bd8e4808049c8f2df283ca63a) | 2026-09-23 | `[main] Upgrade important CI environment (#73308)` |
| [05f8dc12a3](https://github.com/apache/airflow/commit/05f8dc12a34eb3420499e115adbdc1bfb3805b35) | 2026-09-23 | `Document sandbox enforcement, teardown and cost-limit scope for agents (#73589)` |
| [f10a3de113](https://github.com/apache/airflow/commit/f10a3de113680203c72f732cbd7807cebd18443c) | 2026-09-23 | `Add a guide to developing and testing Common AI tasks locally (#73602)` |
| [88c53eddf0](https://github.com/apache/airflow/commit/88c53eddf01d67dd05cffd847f76c10deea4f959) | 2026-09-23 | `Fix stale and duplicated content in the 'common.ai' provider docs (#73567)` |
| [04e285b1ea](https://github.com/apache/airflow/commit/04e285b1eace65eca24cd68cb9c5af014391a7a7) | 2026-09-23 | `Cancel the agent run when a common.ai LLM or agent task is killed (#73495)` |
| [6ae7be58a1](https://github.com/apache/airflow/commit/6ae7be58a13ae478a11f8b833ae20505c29cbd10) | 2026-09-23 | `Reject non-string prompts in LLMFileAnalysisOperator before reading files (#71734)` |
| [f0e82be316](https://github.com/apache/airflow/commit/f0e82be31634fd784abce417f4b89f31ae1af4ae) | 2026-09-23 | `Add json line support for DocumentLoaderOperator (#72246)` |
| [ab2677888c](https://github.com/apache/airflow/commit/ab2677888ce51b073798af18a7a5f9b14ea65a3d) | 2026-09-22 | `Lead the common.ai docs with a runnable quick start and a verifiable result (#73556)` |
| [002e4d0866](https://github.com/apache/airflow/commit/002e4d0866d1d4f2dac40f0c662f5e2e1703840d) | 2026-09-22 | `Nest the 'common.ai' docs sidebar and lead with features and providers (#73548)` |
| [af3ba4c3a7](https://github.com/apache/airflow/commit/af3ba4c3a72ceba130d4db0b0b99b893923f515f) | 2026-09-22 | `Add use-case pages to the common.ai provider docs (#73542)` |
| [55b8e9a47b](https://github.com/apache/airflow/commit/55b8e9a47b9b865d1ae7e58a6a1043ccad9d18a5) | 2026-09-22 | `Add an address-layer egress allowlist for hosted sandboxes (#73534)` |
| [018169c548](https://github.com/apache/airflow/commit/018169c5489ab1d5ea51391248feb2ce9d289cef) | 2026-09-22 | `Reject durable replay and HITL review when an agent holds a SandboxToolset (#73529)` |
| [306cab626e](https://github.com/apache/airflow/commit/306cab626ea263d5156eda3b54c3f71d4a73c65e) | 2026-09-22 | `Rename the common.ai retry policies page to cover both policies (#73526)` |
| [4aeb647a51](https://github.com/apache/airflow/commit/4aeb647a51a9ea2a0cb9fee04939078d175cf34f) | 2026-09-22 | `Fix 'common.ai' Anthropic models failing against anthropic 1.x in the CI image (#73511)` |
| [90107b5081](https://github.com/apache/airflow/commit/90107b5081af5cf83dc406f1283fc41eb6d5fc81) | 2026-09-22 | `Reorganize 'common.ai' provider docs into topic-based navigation (#73523)` |
| [3eabbb5958](https://github.com/apache/airflow/commit/3eabbb59586f3c4f321894a31a423256513e2244) | 2026-09-22 | `Replace retired gemini-2.0-flash example model in common.ai Vertex docs (#73516)` |
| [24b65d1733](https://github.com/apache/airflow/commit/24b65d1733b655afdd4e16a0eac904fba6aadc56) | 2026-09-22 | `Add ClassifierRetryPolicy and keep LLMRetryPolicy as the text-model policy it was (#73501)` |
| [9e689545c9](https://github.com/apache/airflow/commit/9e689545c94d200f853ceab7d3e4981da29fcc99) | 2026-09-21 | `Let LLMRetryPolicy run on a classifier model with author-defined categories (#73450)` |
| [814ce91f73](https://github.com/apache/airflow/commit/814ce91f73b3989c4935ae194a7bbb154625225e) | 2026-09-21 | `Add a deferrable batch execution mode to common.ai (#72938)` |
| [9100ca8a4e](https://github.com/apache/airflow/commit/9100ca8a4e514bd21a2ffe63b7a3e22b0c0ecca3) | 2026-09-21 | `Reject allowed_tables=None in SQLToolset so only omitting it allows every table (#73452)` |
| [ae4343cad4](https://github.com/apache/airflow/commit/ae4343cad4551da310575121749ce53723b46d27) | 2026-09-21 | `Reject empty allowed_tables in SQLToolset instead of allowing all tables (#73381)` |
| [51876b066a](https://github.com/apache/airflow/commit/51876b066a0b0406992233b224e3cd5a856b40ff) | 2026-09-21 | `Add a Modal backend for the sandbox toolset (#72910)` |
| [834b6af975](https://github.com/apache/airflow/commit/834b6af975fd799aeed3657b4823a37346678859) | 2026-09-21 | `Add a decision policy so an LLM operator asks a person when the model is unsure (#73368)` |
| [134b733231](https://github.com/apache/airflow/commit/134b7332319d78f81facc66b085f764e84aa5bcd) | 2026-09-21 | `Add support for TypeSafe Jev classifier models (#73363)` |
| [ed72629410](https://github.com/apache/airflow/commit/ed72629410a96de1ac81df80fb1f3dc3048d1ee0) | 2026-09-20 | `Add branch_descriptions to LLMBranchOperator so the model reads what each branch means (#73367)` |
| [1dc7efe27a](https://github.com/apache/airflow/commit/1dc7efe27ab198189f03a4b581d4a3641a48ecac) | 2026-09-20 | `Add a decision guide for choosing between common.ai toolsets (#72936)` |
| [23c8d82087](https://github.com/apache/airflow/commit/23c8d820870074f5756321bb812057556b3cb90d) | 2026-09-20 | `Add GCS support to the DataFusion object storage layer (#73370)` |
| [1050685b72](https://github.com/apache/airflow/commit/1050685b72110a6dd25dd56e545f6bbbf02b1946) | 2026-09-19 | `Add connection-driven provider failover for common.ai LLM calls (#72156)` |
| [2a47d8c334](https://github.com/apache/airflow/commit/2a47d8c33470e8842244217b8498a5f9d7c25e97) | 2026-09-19 | `Fix LLMBranchOperator sending branch options in a different order on each worker (#73366)` |
| [3c19778c2e](https://github.com/apache/airflow/commit/3c19778c2ec4ad8e6ec7155ab56315c423090a77) | 2026-09-19 | `Allow DataSourceConfig to represent a plain database table (#73273)` |
| [d878befd4c](https://github.com/apache/airflow/commit/d878befd4c6043c84f9d2f2e01cdf0c466b05895) | 2026-09-18 | `Document how retry policies and durable execution work together (#73160)` |
| [42741924a7](https://github.com/apache/airflow/commit/42741924a79f7e19dc96672a2c4f7f0bfe93beb2) | 2026-09-18 | `Support assigned reviewers in LLM approval reviews (#72157)` |
| [833b61fadc](https://github.com/apache/airflow/commit/833b61fadc1ff4ec9b3a915bccbd4d35c7e3df2e) | 2026-09-17 | `Stamp Airflow run identity onto agent runs and traces (#73275)` |
| [66c31fa7f0](https://github.com/apache/airflow/commit/66c31fa7f080732b6fc865397f4481e6faa6e254) | 2026-09-17 | `Document usage_limits on all common.ai LLM operators (#73283)` |
| [d318d5484f](https://github.com/apache/airflow/commit/d318d5484f3db618b84534854ce658ab034405b2) | 2026-09-17 | `Fail LLMOperator approval at parse time on Airflow cores older than 3.1 (#73261)` |
| [08a20fe2d7](https://github.com/apache/airflow/commit/08a20fe2d75c55e9816be6c6865961425bfffe7e) | 2026-09-17 | `Support notifiers in LLM approval reviews (#72159)` |
| [2a1ba5e960](https://github.com/apache/airflow/commit/2a1ba5e960f555483a31e8779e0dae4be3e9805c) | 2026-09-16 | `Support timeout defaults in LLM approval reviews (#72155)` |
| [dcd360f745](https://github.com/apache/airflow/commit/dcd360f7454780ec4602c6cba3a8bff9d7b10d00) | 2026-09-15 | `Fix common ai Azure OpenAI docs (#73024)` |
| [efea40b510](https://github.com/apache/airflow/commit/efea40b510814126ea6a91d6bb961a04db679377) | 2026-09-15 | `Make LLM retry policy failure model documentation more accurate (#73158)` |
| [4c3ec9cbae](https://github.com/apache/airflow/commit/4c3ec9cbae3a45424526d5c1254332f614e3cb3f) | 2026-09-15 | `Support per-run cost limits in common.ai LLM and Agent operators (#71403)` |
| [c6b151d395](https://github.com/apache/airflow/commit/c6b151d39531ff5edd3a50b53fdddf4f1b14eb52) | 2026-09-13 | `Fix 'DocumentLoaderOperator' validation errors naming the wrong argument (#73053)` |
| [fab25d9fd0](https://github.com/apache/airflow/commit/fab25d9fd0456c201d45ed910729b5a86bb84702) | 2026-09-13 | `Report the Airflow version error first when HITL review needs 3.1+ (#73052)` |
| [0bac61574a](https://github.com/apache/airflow/commit/0bac61574a5b6f49ae930304298650e3c94681e9) | 2026-09-12 | `Restore Dag-parse-time validation for common.ai operator arguments (#70628)` |
| [173871e84e](https://github.com/apache/airflow/commit/173871e84ee6c70fa567a5f01005716ac6305839) | 2026-09-11 | `Document what the LLM can and cannot do in retry policies (#72947)` |
| [721fb3a3f5](https://github.com/apache/airflow/commit/721fb3a3f598b16d4811c49096fbcfdac45b9c07) | 2026-09-11 | `Add TypedDict type hints for AirflowPlugin list fields (#69761)` |
| [c10185f281](https://github.com/apache/airflow/commit/c10185f281d2b91b6a42dc1b2abdd4cbe9e4f217) | 2026-09-10 | `Fix PydanticAI vendor connections not resolving from secrets backends (#72853)` |

## 0.9.0

Latest change: 2026-09-10

| Commit | Committed | Subject |
|---|---|---|
| [209e34c502](https://github.com/apache/airflow/commit/209e34c5022a78c7691ac68a50f60d976242e17d) | 2026-09-10 | `Prepare providers release 2026-09-09 (#72834)` |
| [428e873c9f](https://github.com/apache/airflow/commit/428e873c9fc0ce164dadf42bd51f8223fc9c60a0) | 2026-09-09 | `Support full downstream skip on LLM branch reject (#72183)` |
| [17ffe26979](https://github.com/apache/airflow/commit/17ffe26979ea2f911a34b1c5b368fcf26fb886a7) | 2026-09-09 | `Add drift tripwires for common.ai Vertex model prefix (#72152)` |
| [af0704ed5b](https://github.com/apache/airflow/commit/af0704ed5b2eaa3815eaa68c1f7c05c2be533589) | 2026-09-09 | `replaced airflow.utils.state (#72446)` |
| [6d4808b4e8](https://github.com/apache/airflow/commit/6d4808b4e802aacf6cf3a08dbb2272fadbb45951) | 2026-09-05 | `Add require_approval preflight check to @task.llm_schema_compare (#71688)` |
| [c77ec694d1](https://github.com/apache/airflow/commit/c77ec694d1a1cfa1c12baacc5184cfd03b734206) | 2026-09-05 | `Fix LlamaIndexHook docs to stop claiming Ollama/vLLM support (#72013)` |
| [b3b62fa8cf](https://github.com/apache/airflow/commit/b3b62fa8cf3c32cb45bb2815385a2af498300754) | 2026-09-03 | `Add unit tests for common AI provider exceptions (#72082)` |
| [da2d9fde79](https://github.com/apache/airflow/commit/da2d9fde79ca466bf41f649856485577f35c6ebc) | 2026-08-28 | `Document the missing resource category in common.ai retry policy docs (#72189)` |
| [3d4216a7c1](https://github.com/apache/airflow/commit/3d4216a7c1fef4ab5bd15deea3826688559c7e37) | 2026-08-28 | `Fix common.ai Vertex model example to use a valid pydantic-ai prefix (#72011)` |
| [44ea07505c](https://github.com/apache/airflow/commit/44ea07505c6e312a6322dbdb2b72cdb79b4484c4) | 2026-08-27 | `Skip downstream tasks on LLMBranchOperator reject (#71073)` |
| [1e0f48ce6d](https://github.com/apache/airflow/commit/1e0f48ce6d08e537e4e4583445e7df2a9225bd88) | 2026-08-27 | `Support bzip2 and xz compressed inputs in LLM file analysis (#70302)` |
| [6f78320a8c](https://github.com/apache/airflow/commit/6f78320a8c411f0b835a8895fce422d3fb3fa3bb) | 2026-08-27 | `Sync connection UI metadata in provider.yaml with hook definitions (#72087)` |
| [98747f873f](https://github.com/apache/airflow/commit/98747f873f247f5bb378cb8012447103610a4fc3) | 2026-08-24 | `Fix Vertex AI hook silently discarding credentials when vertexai flag is set (#72012)` |
| [08655577b3](https://github.com/apache/airflow/commit/08655577b32b29a38ca28b07fdf8007fe22c889b) | 2026-08-23 | `Document LLMFileAnalysisOperator's inherited LLM and HITL parameters (#71856)` |
| [a4b6b77e68](https://github.com/apache/airflow/commit/a4b6b77e6832a0047d6857544a927b3108e7ed94) | 2026-08-23 | `add .md file support in LLMFileAnalysisOperator (#71611)` |
| [7991cd81c7](https://github.com/apache/airflow/commit/7991cd81c7713c405d2d69248fa4eb5d078c649b) | 2026-08-23 | `Add test_connection support to LangChainHook and LlamaIndexHook (#71841)` |
| [2811044379](https://github.com/apache/airflow/commit/28110443797d37eb8cb9153cbf2e14502b616956) | 2026-08-22 | `Add BaseManagedAgentToolset for vendor-managed AI agents  (#71946)` |
| [00f1457ebf](https://github.com/apache/airflow/commit/00f1457ebfb650406e7cb29325ce3f1d252ce86a) | 2026-08-21 | `Fix reversed credential precedence in Bedrock hook docstring (#71826)` |
| [d21f0687de](https://github.com/apache/airflow/commit/d21f0687de3081e7446324c8473d8b6eccde663e) | 2026-08-21 | `Correct the common-ai toolset list and document the shields extra (#71819)` |
| [47dd611cfd](https://github.com/apache/airflow/commit/47dd611cfdb4e193c7fd448a0a24c52a1ca0b501) | 2026-08-20 | `[main] Upgrade important CI environment (#71590)` |

## 0.8.0

Latest change: 2026-08-19

| Commit | Committed | Subject |
|---|---|---|
| [e361f70cf5](https://github.com/apache/airflow/commit/e361f70cf5e9c7a9f1b1bb33cc6e4944cfc86a24) | 2026-08-19 | `Prepare providers release 2026-08-18 (#71794)` |
| [d6af65e268](https://github.com/apache/airflow/commit/d6af65e26802390bb2cb45c80c398a209b5518eb) | 2026-08-19 | `Document the dedicated pydantic-ai vendor connection types (#71774)` |
| [8b01746b41](https://github.com/apache/airflow/commit/8b01746b41b5d62883e876d636ca3eca57801d07) | 2026-08-19 | `Document the common-ai MCPHook (#71817)` |
| [f1f02f9ef9](https://github.com/apache/airflow/commit/f1f02f9ef9cb8de5a055a5b6b92d029a97d97673) | 2026-08-19 | `Document the common-ai LangChain and LlamaIndex connection types (#71818)` |
| [b5cdd5607e](https://github.com/apache/airflow/commit/b5cdd5607e2a75fb576ad9a0c5323ee85da0e78c) | 2026-08-19 | `Fix and expand the common-ai provider's When to use guidance (#71820)` |
| [b997d2b348](https://github.com/apache/airflow/commit/b997d2b34859a25094110f0a201c98520e091dec) | 2026-08-17 | `Add LLMSchemaCompareOperator to the common-ai operator index table (#71738)` |
| [abdf3f8f6a](https://github.com/apache/airflow/commit/abdf3f8f6aa12176eae7d3d97e0ffd192a3b34f1) | 2026-08-13 | `Add SandboxToolset for sandboxed agent shell and file access (#68847)` |
| [0e6ad21034](https://github.com/apache/airflow/commit/0e6ad2103472956d4315d41d0b8335ce1ffecea7) | 2026-08-13 | `[main] CI: Upgrade important CI environment (#70501)` |
| [2ed1196e80](https://github.com/apache/airflow/commit/2ed1196e80e8203389e04be26e9e8f48830eb8ea) | 2026-08-12 | `Support require_approval in LLMSchemaCompareOperator (#71051)` |
| [e8160efd4d](https://github.com/apache/airflow/commit/e8160efd4db4389f7894e66d0244b776fc9b5655) | 2026-08-12 | `Let the agent retry on a rejected DataFusion query instead of failing the task (#71445)` |
| [cf4c7690e0](https://github.com/apache/airflow/commit/cf4c7690e04ef59871a6fcb94d0752dfdf54db36) | 2026-08-11 | `Require a lower bound on every dependency in pyproject.toml (#71378)` |
| [f9b72d8ee4](https://github.com/apache/airflow/commit/f9b72d8ee442d5f03b1b554e10668c97f0cfda1e) | 2026-08-09 | `Pin providers in constraints to the versions published in PyPI (#71324)` |
| [c014b912d4](https://github.com/apache/airflow/commit/c014b912d4bf1ac7515cf7f34d8b7b698947d584) | 2026-08-08 | `Bound SQL toolset query results by size, not just row count (#71317)` |
| [787e323ca4](https://github.com/apache/airflow/commit/787e323ca462841a0c098b2be494c20c4b585642) | 2026-08-07 | `Support custom redaction and message length cap in LLMRetryPolicy (#70830)` |
| [43384c7d8b](https://github.com/apache/airflow/commit/43384c7d8bcf1f96b65a88067e002ffb70e6461e) | 2026-08-06 | `Show which LLM providers each Common AI connection type reaches (#70497)` |

## 0.7.0

Latest change: 2026-08-06

| Commit | Committed | Subject |
|---|---|---|
| [55b35f739c](https://github.com/apache/airflow/commit/55b35f739c5fcb0cf88f71a15a42baa2dda75eaa) | 2026-08-06 | `Prepare providers release 2026-08-06 (#71219)` |
| [0aeec0c796](https://github.com/apache/airflow/commit/0aeec0c79626ae0deada0022636601419526a2ef) | 2026-08-05 | `Render multi-branch review choices as a multi-select (#71046)` |
| [bbb3c06610](https://github.com/apache/airflow/commit/bbb3c0661094ceeec1e549f5d6aa8b0de741b9cc) | 2026-08-04 | `Support require_approval in LLMBranchOperator (#70651)` |
| [c1639315cc](https://github.com/apache/airflow/commit/c1639315cce7f26922f595cde321a7e5c85abba6) | 2026-08-03 | `Prepare providers release 2026-08-01 (#70932)` |
| [8ef95e77a6](https://github.com/apache/airflow/commit/8ef95e77a629611794cc7bffa1183f6ebe7004cf) | 2026-07-31 | `Fix flaky secrets masking test in LLMRetryPolicy (#70823)` |
| [fbac2f5ce1](https://github.com/apache/airflow/commit/fbac2f5ce19f9273974af76031d3e04854b3694f) | 2026-07-31 | `Add a Retry Policies category to the provider registry (#70499)` |
| [694e5b5035](https://github.com/apache/airflow/commit/694e5b5035276f5893cf5420cd5fe5414b728ff4) | 2026-07-31 | `Redact secrets from LLMRetryPolicy classification prompts (#70229)` |
| [77838ed374](https://github.com/apache/airflow/commit/77838ed374f1dca38004785056ca1dd24061214e) | 2026-07-30 | `Validate common AI tool-call arguments to enable pydantic-ai retries (#70096)` |
| [682cf06525](https://github.com/apache/airflow/commit/682cf06525cd3f7006b8c1b46c42c7102d84373c) | 2026-07-29 | `Revert AWS services toolset for common AI provider  (#70695)` |
| [4a73814adb](https://github.com/apache/airflow/commit/4a73814adb02a403eb37882d0b9b82ad3c93c53d) | 2026-07-28 | `Use common.compat.sdk for timezone imports in providers (#70492)` |
| [9e00182809](https://github.com/apache/airflow/commit/9e001828094a9103112d93e3762b65ef91cd93a7) | 2026-07-28 | `Support '.txt' files in 'LLMFileAnalysisOperator' (#70431)` |
| [e1e93e682d](https://github.com/apache/airflow/commit/e1e93e682d05c8f993fca46293bdb8d23695bb19) | 2026-07-27 | `Document the sql extra required for LLMSQLQueryOperator (#70564)` |
| [4836f7b9f1](https://github.com/apache/airflow/commit/4836f7b9f1d6896da027f5b4d56421ff28aae7cc) | 2026-07-27 | `Mark common.ai provider as not ready for release (#70481)` |
| [2f7f70ba95](https://github.com/apache/airflow/commit/2f7f70ba95eb8d047f2fd6f3c98eadff44c835a4) | 2026-07-24 | `Remove noqa:S101 from production code (#70378)` |
| [f7360776e4](https://github.com/apache/airflow/commit/f7360776e4450b2a58603b3cc2ebc5961b2c2bf0) | 2026-07-24 | `Mark KubernetesPodOperator and AgentOperator as durable capable (#70289)` |
| [f24e8fe655](https://github.com/apache/airflow/commit/f24e8fe655166c8258ec4ec51e1361635a152ba6) | 2026-07-24 | `Validate template fields after rendering in common.ai operators (#70338)` |
| [832d0a5506](https://github.com/apache/airflow/commit/832d0a5506a5ecb4dddb47fac8a5c2fb072b221a) | 2026-07-24 | `Support cloud URI globs in DocumentLoaderOperator (#70299)` |
| [8e63d9bbc7](https://github.com/apache/airflow/commit/8e63d9bbc77ed0b1fa1e68ca4ab8d5c9cee6a8cf) | 2026-07-23 | `Prepare providers release 2026-07-22 (#70256)` |
| [532e7d0911](https://github.com/apache/airflow/commit/532e7d0911cf109d14581c3f42281b40e08af6aa) | 2026-07-22 | `Allow Common AI SQL imports without DataFusion (#69990)` |
| [42f68d429d](https://github.com/apache/airflow/commit/42f68d429d6495ccbc8f5f8c281de80325ba8f7c) | 2026-07-22 | `Fix HITL review showing altered agent output to reviewers (#70070)` |
| [1073e4935e](https://github.com/apache/airflow/commit/1073e4935eed1c31ca5c816fb3053302a7fc99cb) | 2026-07-22 | `Fix 'LLMSQLQueryOperator' not stripping single-line markdown code fences (#70137)` |
| [c49e1c917e](https://github.com/apache/airflow/commit/c49e1c917ea2729eb862daad40f340a9d7dd6c4c) | 2026-07-21 | `Harden common.ai SQLToolset allowed_tables against function/COPY bypass (#70134)` |
| [6ec5fa0647](https://github.com/apache/airflow/commit/6ec5fa06472192d27285927bfe32f60ee7eb5d4b) | 2026-07-21 | `Fix toolsets python-modules check for common.ai provider (#70181)` |
| [7a41261811](https://github.com/apache/airflow/commit/7a41261811bdd8985284d7aa87b0524ee1b323ab) | 2026-07-21 | `Add toolset as a provider module category (#70122)` |
| [eddaa67f5b](https://github.com/apache/airflow/commit/eddaa67f5bc77e8ba63e645ae73948f25bbde8f6) | 2026-07-20 | `Add AWS services toolset for agents to access 1000+ APIs (#70087)` |
| [69509289c9](https://github.com/apache/airflow/commit/69509289c9682c6efec578731b52f810402bd1d9) | 2026-07-19 | `Preserve output_type through human approval in LLM operators (#70075)` |
| [d6246920c3](https://github.com/apache/airflow/commit/d6246920c30520e0d78319a4f74a76f35058ee93) | 2026-07-19 | `Fix DocumentLoaderOperator ignoring unknown parser on byte input (#70071)` |
| [ffde96203e](https://github.com/apache/airflow/commit/ffde96203e76c0c27ccf1ae6eeaad270653248bf) | 2026-07-18 | `Reject unsupported require_approval in LLM branch and schema compare operators (#70069)` |
| [daf347bf61](https://github.com/apache/airflow/commit/daf347bf61c0eb1b39ecffd43fb31c175eb2c490) | 2026-07-18 | `Fix '@task.llm_branch' import failure on Task SDK-only workers (#70068)` |
| [771c09c5f2](https://github.com/apache/airflow/commit/771c09c5f204a3d790d7a5b25be4cff73f316f42) | 2026-07-17 | `Fix common.ai durable execution skipping Toolset-capability tools (#69881)` |
| [97fc3f8d81](https://github.com/apache/airflow/commit/97fc3f8d81456a4b1ac2376d0bbb2c2507de777b) | 2026-07-16 | `Add self-hosted model guide for the common.ai provider (#69867)` |
| [c8d313a5d2](https://github.com/apache/airflow/commit/c8d313a5d250018f87d4c43695298a27713dac20) | 2026-07-16 | `[main] Upgrade important CI environment (#69694)` |
| [b6ae6686c3](https://github.com/apache/airflow/commit/b6ae6686c33a4ca158c763bcf2477e5d4846a572) | 2026-07-16 | `Add pydantic-ai capability matrix references doc to Common AI (#69887)` |
| [663a792038](https://github.com/apache/airflow/commit/663a79203891e04111e4a0cea079cc34011a9ad9) | 2026-07-15 | `Support excluding files from 'common.ai' Agent Skills discovery (#69924)` |
| [10529542d4](https://github.com/apache/airflow/commit/10529542d482c6293f454748fa87cd46d93c0aef) | 2026-07-14 | `Update retired model ids and fill doc gaps in common.ai provider docs (#69711)` |
| [c382278eac](https://github.com/apache/airflow/commit/c382278eacae9349f44d4134b6525ad8724a62ca) | 2026-07-13 | `Add quick start guide to common.ai provider docs (#69552)` |
| [bec335f1cb](https://github.com/apache/airflow/commit/bec335f1cb4d20a3f94a2d462734021d2d0dda3f) | 2026-07-12 | `Add dataclasses-json floor to common.ai llamaindex extra (#69755)` |
| [30e6372af4](https://github.com/apache/airflow/commit/30e6372af494a0d1f333633e97ee3794102fcdfd) | 2026-07-10 | `Guard code_mode example DAG on SQLToolset import (#69677)` |
| [66b23a672b](https://github.com/apache/airflow/commit/66b23a672b04e82da0821febfac333d04c530423) | 2026-07-10 | `Document the dynamic 'system_prompt' pattern for common-ai agents (#69636)` |
| [6ea3de0762](https://github.com/apache/airflow/commit/6ea3de07624762a037364c3ea3a4e13a1d8c3f3e) | 2026-07-10 | `Add feature-comparison table and toolset links to common.ai provider docs (#69649)` |
| [1a1c91ba84](https://github.com/apache/airflow/commit/1a1c91ba84e8b86d04f470c3982d6f215f518e65) | 2026-07-10 | `Add an Examples entry point to the common.ai provider docs (#69650)` |
| [b15c4852bd](https://github.com/apache/airflow/commit/b15c4852bdbeab70b8f9066dafc97b04de609866) | 2026-07-08 | `Document when to use common.ai vs vendor-specific AI providers (#69551)` |
| [2e56ce0712](https://github.com/apache/airflow/commit/2e56ce0712a33ec35f5fd2841c1bb56e1875d043) | 2026-07-08 | `Use task state store for 'common.ai' durable execution on Airflow 3.3+ (#68926)` |

## 0.6.0

Latest change: 2026-07-06

| Commit | Committed | Subject |
|---|---|---|
| [d19a68a152](https://github.com/apache/airflow/commit/d19a68a152dfc1887450336e236206c4c96f56ef) | 2026-07-06 | `Prepare providers release 2026-07-06 (#69486)` |
| [62d451d623](https://github.com/apache/airflow/commit/62d451d62350194b9af7b4658e698d5c18eb0383) | 2026-07-06 | `Document each provider's optional extras in its docs index (#69478)` |
| [f87aa58e09](https://github.com/apache/airflow/commit/f87aa58e09d18710ef6db57d2f4661a28f6ba6e6) | 2026-07-04 | `Migrate common.ai provider to pydantic-ai 2.x and remove the <2 cap (#69358)` |
| [e29d36f527](https://github.com/apache/airflow/commit/e29d36f527b62a96040992d10e826934e4dddf71) | 2026-07-02 | `Add 'env_provider' and 'Extra.env' support to MCP stdio transport (#69225)` |
| [e0a1726aa5](https://github.com/apache/airflow/commit/e0a1726aa586800ec65e2626b4d110b83ecc88fa) | 2026-07-01 | `[main] Upgrade important CI environment (#68933)` |
| [026aa842ef](https://github.com/apache/airflow/commit/026aa842efa33dceecedd2754f8f514bd55fe0d1) | 2026-06-28 | `Fix inconsistency between generated provider docs and pyproject.toml (#68991)` |
| [a1daaf1b60](https://github.com/apache/airflow/commit/a1daaf1b60ea30764e2f02a07fd27aa5146595f6) | 2026-06-27 | `Replace deprecated 'pydantic-ai' MCP classes with 'MCPToolset' in 'common.ai' (#69006)` |

## 0.5.0

Latest change: 2026-06-19

| Commit | Committed | Subject |
|---|---|---|
| [ddb63a4a1a](https://github.com/apache/airflow/commit/ddb63a4a1a16ea6841592913fff48a4ae51f0095) | 2026-06-19 | `Resolve common.ai '# use next version' pin to common-compat 1.15.0 (#68740)` |
| [0236c5775d](https://github.com/apache/airflow/commit/0236c5775db8cc9abeaddbc02a63d3e794565c0d) | 2026-06-19 | `Prepare provider documentation 2026-06-16 (#68642)` |
| [531bfab9de](https://github.com/apache/airflow/commit/531bfab9dee3ccdd0cea1e679f6de23b1b88b3b6) | 2026-06-19 | `Add 'message_history' to 'AgentOperator' for multi-turn agent sessions (#68648)` |
| [db26df7d16](https://github.com/apache/airflow/commit/db26df7d1650f20454ffaa19d16be33fef2f8b13) | 2026-06-18 | `fix: Verify durable cached agent steps match the request before replay (#68372)` |
| [57593bb188](https://github.com/apache/airflow/commit/57593bb1881ed909c08fe471df29262bc8488e3a) | 2026-06-18 | `Add code mode (Monty sandbox) to common.ai AgentOperator (#68407)` |
| [58480dd838](https://github.com/apache/airflow/commit/58480dd8386b3c876bf3878143ef7658faced800) | 2026-06-16 | `Fix common.ai example DAGs failing to parse without the sql extra (#68497)` |
| [b193ced28a](https://github.com/apache/airflow/commit/b193ced28a79ba567d36d95ad26445fb4719794a) | 2026-06-16 | `Enforce SQLToolset allowed_tables on queries, not just discovery (#68487)` |
| [c03460ed9d](https://github.com/apache/airflow/commit/c03460ed9ddf342469dccc39f7094ddae6c72226) | 2026-06-16 | `common.ai: Park approval reviews in awaiting_input on Airflow 3.3+ (#68489)` |
| [eee0b99826](https://github.com/apache/airflow/commit/eee0b99826e8857e0a339245454478217d6bcca3) | 2026-06-15 | `Fix 'LlamaIndexEmbeddingOperator' returning 'vector=None' for every chunk (#68491)` |
| [b4ae8743ab](https://github.com/apache/airflow/commit/b4ae8743ab12c0d117c01f0029d5eb5faf963adc) | 2026-06-15 | `Bump vite (#68580)` |
| [6f5172b770](https://github.com/apache/airflow/commit/6f5172b770300789084f1f3119f4a93835c00fbe) | 2026-06-15 | `Informatica provider: Add SQL auto-lineage and selective lineage control (#66612)` |
| [74a52cf5d3](https://github.com/apache/airflow/commit/74a52cf5d3d99b22deb46a1d0bcf98ad9ac68f31) | 2026-06-14 | `Rename task_store/asset_store to task_state_store/asset_state_store (#68438)` |
| [1c40bfb27e](https://github.com/apache/airflow/commit/1c40bfb27eca87e4a9b939db5de3c254dd32ec95) | 2026-06-12 | `Access AgentRunResult.usage as a property in common.ai logging (#68405)` |
| [6b01a04c2f](https://github.com/apache/airflow/commit/6b01a04c2f5a02647833b50de49144e42e920ae3) | 2026-06-12 | `docs: Explain the agent tool boundary in common.ai security docs (#68404)` |
| [adf903571b](https://github.com/apache/airflow/commit/adf903571bb65dfdb0394099038035f6621f2232) | 2026-06-07 | `Add spec_file support to PydanticAIHook.create_agent (#67788)` |
| [6769feb82e](https://github.com/apache/airflow/commit/6769feb82e1d8e8f71b29a81691cd00680ebe41a) | 2026-06-07 | `Return common.ai SQLToolset errors to the agent so it self-corrects (#68117)` |
| [f636d83bd9](https://github.com/apache/airflow/commit/f636d83bd9559833667d0a582b06d4ddd75b0616) | 2026-06-07 | `[main] Upgrade important CI environment (#68163)` |
| [db9c9cc94d](https://github.com/apache/airflow/commit/db9c9cc94ded2f5b35833bde7049f816491723ea) | 2026-06-07 | `Bump pydantic-ai-slim to resolve dependabot (#68105)` |
| [a77dcb6cc9](https://github.com/apache/airflow/commit/a77dcb6cc96a7cefba70a568f65720a87cc40e35) | 2026-06-06 | `Allow DESCRIBE/SHOW in common.ai SQLToolset read-only queries (#68102)` |
| [d88504564c](https://github.com/apache/airflow/commit/d88504564c506e7edfbd64cb0589f6ac9d6263c5) | 2026-06-06 | `Support multi-schema introspection in common.ai SQLToolset (#68103)` |
| [d4a5294dce](https://github.com/apache/airflow/commit/d4a5294dcef72f61be040db597c4fd685dec42fb) | 2026-06-06 | `Add token_provider for short-lived MCP auth in common.ai (#68104)` |
| [db6ce848ba](https://github.com/apache/airflow/commit/db6ce848baf69fc74e0d1d6337da6b84ff749f3b) | 2026-06-05 | `Improve AIP progress tracker example for accuracy (#68037)` |
| [1a1b131fd5](https://github.com/apache/airflow/commit/1a1b131fd587c3182c8bda84e3470dcb8169066e) | 2026-06-03 | `Fix XCom deserialization of Pydantic models in LangChain 10-K example (#67930)` |

## 0.4.0

Latest change: 2026-06-03

| Commit | Committed | Subject |
|---|---|---|
| [2cd797027e](https://github.com/apache/airflow/commit/2cd797027e9b3c30255f6b24c6ea6a276725cfa6) | 2026-06-03 | `Prepare provider documentation 2026-06-02 (#67920)` |
| [08d7f63343](https://github.com/apache/airflow/commit/08d7f633437caa22fe508c1c141f712af3c87f2a) | 2026-06-02 | `Fix common.ai 10-K example DAGs for Pydantic XCom output change (#67924)` |
| [6a95da5e98](https://github.com/apache/airflow/commit/6a95da5e98d755860aec60bf946017bbc5e7442e) | 2026-06-02 | `Register operator-declared XCom classes from a worker-side DAG walk (#67875)` |
| [24ff00e7d0](https://github.com/apache/airflow/commit/24ff00e7d0b57abd03f3226f61e59217313973cb) | 2026-06-02 | `common-ai: Honour serialize_output=True on LLMFileAnalysisOperator (#67858)` |
| [10244e310c](https://github.com/apache/airflow/commit/10244e310c4a4847e6c3693f2a7142f1f3ab4956) | 2026-06-01 | `Add SEC 10-K analysis example using LangChain for Common.ai provider (#67727)` |
| [c68247ecd3](https://github.com/apache/airflow/commit/c68247ecd3f3bacb94a643749aa93fa83308b41e) | 2026-06-01 | `Add 'OpenTelemetry' tracing for 'common.ai' Pydantic AI agents (#67792)` |
| [28a205bc87](https://github.com/apache/airflow/commit/28a205bc87eb9cd076be9d0020ad3179517d8c97) | 2026-06-01 | `Add a bridge to expose 'common.ai' toolsets as LangChain tools (#67791)` |
| [86d8b47c88](https://github.com/apache/airflow/commit/86d8b47c88661c1e981369817af49202e64776b3) | 2026-05-31 | `Add Agent Skills support to the Common AI provider (#67786)` |
| [df708b6295](https://github.com/apache/airflow/commit/df708b6295b1a3c1a5d83933c350ad76b83d3d7b) | 2026-05-30 | `Add SEC 10-K financial analysis example DAG using LlamaIndex for Common.ai provider (#67671)` |
| [03c71e50eb](https://github.com/apache/airflow/commit/03c71e50eb23cbb501e79da7848d7a83347a237c) | 2026-05-30 | `Bump common.ai floor to pydantic-ai-slim>=1.71.0 and document capabilities passthrough (#67444)` |
| [b66bf510ab](https://github.com/apache/airflow/commit/b66bf510ab2f1e7f6e407ec75233acae81c48d0c) | 2026-05-29 | `Remove further findings from positional session check (#67712)` |
| [9318bd6250](https://github.com/apache/airflow/commit/9318bd62502bc005491c3a72710b0ffe5e5968c6) | 2026-05-29 | `Return Pydantic model instances through XCom for structured output (#67644)` |
| [4b0db2f40c](https://github.com/apache/airflow/commit/4b0db2f40c8824dbef876176de80dd756615f579) | 2026-05-28 | `Add AIP progress tracker example DAG for common.ai provider (#67660)` |
| [a2d5fa9c43](https://github.com/apache/airflow/commit/a2d5fa9c436ca04050ef4bcbd15e6cf2d68a692f) | 2026-05-27 | `[main] CI: Upgrade important CI environment (#67593)` |
| [585d7aa8e5](https://github.com/apache/airflow/commit/585d7aa8e51a9832235f18a4613386e632da6e58) | 2026-05-26 | `Add prek hook to enforce HTTPException is imported from fastapi (#67367)` |
| [f3f7e909b0](https://github.com/apache/airflow/commit/f3f7e909b0809fa3abedb763443b8079d8921c1e) | 2026-05-25 | `[main] CI: Upgrade important CI environment (#67313)` |
| [325f3774ba](https://github.com/apache/airflow/commit/325f3774ba6dcde31809555a12050b048d79fbc6) | 2026-05-24 | `Accept Sequence[UserContent] in common.ai TaskFlow decorators (#67389)` |
| [477b1482e7](https://github.com/apache/airflow/commit/477b1482e7e242f3717aa7ffc490af4592ada3d3) | 2026-05-23 | `Add prek hook enforcing the "example" tag on example DAGs (#67354)` |
| [c91117a89b](https://github.com/apache/airflow/commit/c91117a89b1503a831d8acaaa1ea5cbd47e61d4b) | 2026-05-21 | `Prevent durable storage tests from leaking hook lineage (#67252)` |
| [b64c302b2e](https://github.com/apache/airflow/commit/b64c302b2e9ab8d6810494551862b3b423b2b6d3) | 2026-05-21 | `Add LlamaIndex operators to common.ai provider (#67121)` |
| [eec2f75e55](https://github.com/apache/airflow/commit/eec2f75e556d9339e4fb059c07d3f356fe8b4984) | 2026-05-20 | `Add 'DocumentLoaderOperator' to 'common.ai' provider (#67120)` |
| [fe1618f9f3](https://github.com/apache/airflow/commit/fe1618f9f328d62480e105b10a8b5d6a38c77fe7) | 2026-05-20 | `Fix LangChain hook tests failing when langchain is not installed (#67237)` |
| [dcdd124431](https://github.com/apache/airflow/commit/dcdd124431aa91e167be3eb27833200c6f24c04f) | 2026-05-20 | `Add ''Langchain'' hook to ''common-ai'' provider (#67192)` |

## 0.3.0

Latest change: 2026-05-19

| Commit | Committed | Subject |
|---|---|---|
| [954b3035cc](https://github.com/apache/airflow/commit/954b3035cc8feb6ef1e13a6715b7c7e47d12932a) | 2026-05-19 | `Prepare providers release 2026-05-19 (#67137)` |
| [c0911ae757](https://github.com/apache/airflow/commit/c0911ae7571297e45ea7f36f827a4ad5fbccb2d8) | 2026-05-18 | `Add 'LLMRetryPolicy' to common-ai provider (#65451)` |
| [8a76a8926e](https://github.com/apache/airflow/commit/8a76a8926e0d592680e48539339a1a01601565d8) | 2026-05-14 | `[main] CI: Upgrade important CI environment (#66843)` |
| [d5efa6224c](https://github.com/apache/airflow/commit/d5efa6224c708c8250f756883f2ed19ae7fbc5af) | 2026-05-09 | `fix: update dependencies to fix dependabot alarms in providers.common.ai (#66628)` |

## 0.2.0

Latest change: 2026-05-05

| Commit | Committed | Subject |
|---|---|---|
| [0778210505](https://github.com/apache/airflow/commit/077821050598e6807c63a497bcb70c420b529d8b) | 2026-05-05 | `Prepare providers release 2026-05-05 (#66424)` |
| [6f306eb780](https://github.com/apache/airflow/commit/6f306eb7809254b8ca4b83ff0d3154313bc38a6c) | 2026-05-04 | `[main] CI: Upgrade important CI environment (#66068)` |
| [e55e108611](https://github.com/apache/airflow/commit/e55e108611117b68ed55be2fe01d1692d0fad3d1) | 2026-05-03 | `fix: update dependencies to fix dependabot alarms in providers.common.ai (#66244)` |
| [1442b522d2](https://github.com/apache/airflow/commit/1442b522d20d09a143689ee406410f8033f3938a) | 2026-05-02 | `Add UsageLimits support to common.ai operators (#66248)` |
| [9b9789ae6b](https://github.com/apache/airflow/commit/9b9789ae6b005692dadb102932ca38efed1ddd28) | 2026-05-01 | `Use contextlib.suppress instead of try-except-pass in providers (#66178)` |
| [582a9edaf6](https://github.com/apache/airflow/commit/582a9edaf638ad6b21efb8f8c3803478feb5ab6f) | 2026-04-28 | `Add Configuration Reference docs page to Common AI provider (#66024)` |
| [29477eaa6f](https://github.com/apache/airflow/commit/29477eaa6f499762d97bbc64ff55b756ccec454f) | 2026-04-27 | `[main] CI: Upgrade important CI environment (#65933)` |
| [3ce6444836](https://github.com/apache/airflow/commit/3ce6444836f61098f9551828c4fe26fb128834b7) | 2026-04-23 | `Providers wave 2026-04-21 (#65614)` |
| [3d40c5e1d0](https://github.com/apache/airflow/commit/3d40c5e1d05d171864ae76b8eb7e5bd978fd1eaf) | 2026-04-22 | `Providers wave 2026-04-21` |

## 0.1.1

Latest change: 2026-04-22

| Commit | Committed | Subject |
|---|---|---|
| [3d40c5e1d0](https://github.com/apache/airflow/commit/3d40c5e1d05d171864ae76b8eb7e5bd978fd1eaf) | 2026-04-22 | `Providers wave 2026-04-21` |
| [3a40713353](https://github.com/apache/airflow/commit/3a40713353c3c61a5463f58f7cbe2836d9c2c043) | 2026-04-20 | `[main] CI: Upgrade important CI environment (#65521)` |
| [4f3b228be1](https://github.com/apache/airflow/commit/4f3b228be1a785ea5df7b89d8d3291ded78fea4d) | 2026-04-20 | `Isolate non-provider mypy hooks per distribution with dedicated .build/ venvs (#65492)` |
| [c5a8b4ba1f](https://github.com/apache/airflow/commit/c5a8b4ba1fe97da7b433c609a3cef3b5110b5c75) | 2026-04-18 | `fix: update dependencies to fix dependabot alarms in providers.common.ai (#65048)` |
| [c18bcd37fc](https://github.com/apache/airflow/commit/c18bcd37fc7918632db93ae95262f78d13b5ca53) | 2026-04-15 | `Simple LLM scenario example based on the Airflow survey data (#65172)` |
| [919f92467d](https://github.com/apache/airflow/commit/919f92467d1ca8d3c19165366f7c8c2f976d6b60) | 2026-04-15 | `Bump vite (#64799)` |

## 0.1.0

Latest change: 2026-04-11

| Commit | Committed | Subject |
|---|---|---|
| [2c9f34cf77](https://github.com/apache/airflow/commit/2c9f34cf778fa1d35df182773a364cdb5d74a947) | 2026-04-11 | `Fix HITL review plugin crash on Airflow < 3.1 due to unconditional im… (#64981)` |
| [f431a3eba7](https://github.com/apache/airflow/commit/f431a3eba7bdc23f087a004fd0179f82f1b9be76) | 2026-04-08 | `Prepare providers release 2026-04-07 (#64864)` |
| [15f365dfff](https://github.com/apache/airflow/commit/15f365dfff3a329f3588532d33fb52d9545ed607) | 2026-04-06 | `Remove dependabot alarms in common.ai provider npm dependencies (#64790)` |
| [c4a209ba0e](https://github.com/apache/airflow/commit/c4a209ba0ec1749ce0d0ac561fb22feba5bad567) | 2026-04-04 | `Load hook metadata from YAML without importing Hook class (#63826)` |
| [9cad4acf06](https://github.com/apache/airflow/commit/9cad4acf06ee0794b761daf553b831b4b2bde284) | 2026-04-02 | `Make common-ai provider to ready state (#64188)` |
| [9fd607d3e5](https://github.com/apache/airflow/commit/9fd607d3e525586bc3968552a24d1c1fe783729a) | 2026-03-31 | `Fix Common AI HITL review write endpoints forbidden errors (#64550)` |
| [048e2813e1](https://github.com/apache/airflow/commit/048e2813e14550bce19a12d0f1dd5bf9f6c8ce0b) | 2026-03-30 | `CI: Upgrade important CI environment (#64451)` |
| [48f0a72a0f](https://github.com/apache/airflow/commit/48f0a72a0f728e6678e3c69a5beee381072c880a) | 2026-03-30 | `TUI: add full-screen interactive TUI for PR triage and review (#63773)` |
| [4a5ef8e516](https://github.com/apache/airflow/commit/4a5ef8e516f4f11d174764577b896e4844bcc2a0) | 2026-03-30 | `Add 4-day cooldown for pnpm dependency resolution (#64337)` |
| [33fa95c176](https://github.com/apache/airflow/commit/33fa95c176ae1c02ea036fabd848e9b5d46fc28c) | 2026-03-28 | `Compat sdk conf follow-up: Celery, Common AI, FAB, Edge3 (#64292)` |
| [abfda18a46](https://github.com/apache/airflow/commit/abfda18a46177e66f92424df274c22d1cafd5b63) | 2026-03-27 | `Add 4-day cooldown for uv dependency resolution (#64249)` |
| [efdc08e986](https://github.com/apache/airflow/commit/efdc08e98696623e9601e39fad11e79f46f8e8e0) | 2026-03-26 | `Fix LLMApprovalMixin to enforce allow_modifications in execute_complete (#64244)` |
| [3bec5d6181](https://github.com/apache/airflow/commit/3bec5d61818bb49d3d706ef99ca71507c466ae6a) | 2026-03-26 | `AIP-99: Add LLMFileAnalysisOperator and @task.llm_file_analysis (#64077)` |
| [526768d721](https://github.com/apache/airflow/commit/526768d72171fb91bd175adca9f49deaa7949848) | 2026-03-26 | `[main] Upgrade important CI environment (#64239)` |
| [89c8268101](https://github.com/apache/airflow/commit/89c8268101192277dc741d6d3cebcbe7f3e065fc) | 2026-03-26 | `Compat sdk conf follow-up for multiple providers (#64161)` |
| [42d24243fb](https://github.com/apache/airflow/commit/42d24243fb37b293714405aa2546f3ce2c5d619e) | 2026-03-26 | `Add docs for using toolsets directly with PydanticAI in any task (#64234)` |
| [221cdd6405](https://github.com/apache/airflow/commit/221cdd640567bc0f8fb9990b1f81258446308182) | 2026-03-26 | `Fix SQLToolset read-only mode bypass via data-modifying CTEs and SELECT INTO (#64173)` |
| [10715fb8a8](https://github.com/apache/airflow/commit/10715fb8a810ac66074226c7538934e748a13197) | 2026-03-25 | `Add durable execution for ''AgentOperator'' & ''@task.agent'' (#64199)` |
| [be8252e628](https://github.com/apache/airflow/commit/be8252e6287b550919379cf15c159d82972a6c91) | 2026-03-19 | `Add Python 3.14 Support (#63520)` |
| [abb42c21ef](https://github.com/apache/airflow/commit/abb42c21ef2b0e5ef2fc2858c70f13a1058d403c) | 2026-03-17 | `Bump sqlglot range to 30+ in common ai (#63784)` |
| [10ccbd0295](https://github.com/apache/airflow/commit/10ccbd0295f48431cd40c7949ed9c3f1deb22396) | 2026-03-17 | `Prefetch next page and add detailed progress for auto-triage (#63770)` |
| [444d45c6ce](https://github.com/apache/airflow/commit/444d45c6ce39f5020e3395a7a1d3e797944f9a4b) | 2026-03-15 | `Add *.iml to .gitignore in all distributions (#63636)` |
| [d22813d0e3](https://github.com/apache/airflow/commit/d22813d0e3fdc12e4d6b08cca6871b8dc3ed3b6c) | 2026-03-14 | `Standardize connection docs labels across providers (#63455)` |
| [356961f8be](https://github.com/apache/airflow/commit/356961f8be9bbcb302ce49e866b754ae2b55bb7c) | 2026-03-14 | `Add ModelRetry handling to DataFusionToolset (#63501)` |
| [44dab1075c](https://github.com/apache/airflow/commit/44dab1075ca8a42b7dafdc99543e8fee9479a592) | 2026-03-12 | `Fix LLMSchemaCompareOperator source count for multi-table db inputs (#63466)` |
| [d349918fa4](https://github.com/apache/airflow/commit/d349918fa4b24d178b77761224260638ab59fe2e) | 2026-03-12 | `SQLToolset: Retry model on query errors (#63358)` |
| [324b5adb17](https://github.com/apache/airflow/commit/324b5adb173f51faacaca080d99f81007126ba44) | 2026-03-11 | `Fix dependabot for common-ai on TS (#63385)` |
| [7f6457f1f4](https://github.com/apache/airflow/commit/7f6457f1f4796b1bcaa0cd85388b6fa896ca4dbb) | 2026-03-11 | `Add Azure OpenAI  & Bedrock support in ''common.ai'' provider (#62816)` |
| [0b2b173625](https://github.com/apache/airflow/commit/0b2b173625d700b76354daf38b76654d286e1cd5) | 2026-03-11 | `AIP-99 Add HITL Review system for AgenticOperator (#63081)` |
| [92ffe9e6c4](https://github.com/apache/airflow/commit/92ffe9e6c48b0d07b80321c6e2bca3c7be539225) | 2026-03-09 | `Prepare providers release 2026-03-09 (#63198)` |
| [da9caffdbb](https://github.com/apache/airflow/commit/da9caffdbbeab1917e1cec5726e50af5f14a5206) | 2026-03-07 | `Add Apache Airflow Provider Registry (#62261)` |
| [230ac53170](https://github.com/apache/airflow/commit/230ac5317002601ab16b8945032eaddde0d4802d) | 2026-03-06 | `AIP-99 Human-in-the-loop approval for LLM (#62898)` |
| [86e63e8a08](https://github.com/apache/airflow/commit/86e63e8a087e160118168582564f0b6da9fea1bc) | 2026-03-05 | `AIP-99: Add MCPToolset and MCPHook for MCP server integration (#62904)` |
| [1184e7cec0](https://github.com/apache/airflow/commit/1184e7cec04a88db362bce38d39936a97d2b13f3) | 2026-03-05 | `AIP:99: Add tool call logging for all AI operators (#62901)` |
| [01f62b990a](https://github.com/apache/airflow/commit/01f62b990a8b0569fd1ddf7044089d27bf72c555) | 2026-03-05 | `AIP-99: Add DataFusionToolset (#62850)` |
| [fe9bc5b2fd](https://github.com/apache/airflow/commit/fe9bc5b2fd3bfaff1cba365b3b7f9c764795d30c) | 2026-03-04 | `Add toolset design guidance to common AI AGENTS.md (#62870)` |
| [318bb25ffc](https://github.com/apache/airflow/commit/318bb25ffc78aa2fbe921042417ece99b83f3665) | 2026-03-04 | `AIP-99: Add 'AgentOperator' and '@task.agent' for agentic LLM workflows (#62825)` |
| [d8c9fefc4e](https://github.com/apache/airflow/commit/d8c9fefc4e4e5338ba7287524e94f2f78204e182) | 2026-03-04 | `AIP-99: Add LLMSchemaCompareOperator (#62793)` |
| [0b5b873a4a](https://github.com/apache/airflow/commit/0b5b873a4af1ce17d44b6bba63a603c15cda6e1b) | 2026-03-03 | `Use conn-fields for Model ID in PydanticAI connection (#62818)` |
| [be73e4f171](https://github.com/apache/airflow/commit/be73e4f171a6bed7810c0ae1860281405db8a4dc) | 2026-03-03 | `Add AGENTS.md to common AI provider (#62824)` |
| [65d76f13e8](https://github.com/apache/airflow/commit/65d76f13e8288874a09b5d9f387da7502249f790) | 2026-03-03 | `Rename connection type pydantic_ai to pydanticai (#62817)` |
| [73d0ee88b5](https://github.com/apache/airflow/commit/73d0ee88b50ddc9c2e1e22250a6a11083b975780) | 2026-03-03 | `Add 'HookToolset' and 'SQLToolset' for agentic LLM workflows (#62785)` |
| [aa36f045d7](https://github.com/apache/airflow/commit/aa36f045d732e392dd7f43b1606855649044cf55) | 2026-03-03 | `Move determine_kwargs and KeywordParameters to SDK DecoratedOperator (#62746)` |
| [60e4529dce](https://github.com/apache/airflow/commit/60e4529dce8888fc7e4993c48c418c8f08564fc7) | 2026-03-03 | `Fix 'common.ai' provider's dependencies (#62753)` |
| [621792df82](https://github.com/apache/airflow/commit/621792df82b69c20cc21338fa818a3c358ec3154) | 2026-03-03 | `Add 'LLMBranchOperator' and '@task.llm_branch' to 'common.ai' provider (#62740)` |
| [0ffb28ed0d](https://github.com/apache/airflow/commit/0ffb28ed0d1d21e3f7a232ebec5dbf6ff13772f8) | 2026-02-28 | `Add ObjectStorage support to LLMSQLQueryOperator via DataFusion (#62640)` |
| [da4ce85ace](https://github.com/apache/airflow/commit/da4ce85ace8e9ef64da84c6b9c8f2e4cc9865bd4) | 2026-02-28 | `Add 'LLMSQLQueryOperator' and '@task.llm_sql' to common.ai provider (#62599)` |
| [2440d19887](https://github.com/apache/airflow/commit/2440d1988732992ca320d197b05afb263692df13) | 2026-02-28 | `Add 'LLMOperator' and '@task.llm' to common.ai provider (#62598)` |
| [840bcf3024](https://github.com/apache/airflow/commit/840bcf30247dd63063bbb054e3c8645f7896fb5b) | 2026-02-27 | `Add 'PydanticAIHook' to 'common.ai' provider (#62546)` |
| [e9fc6bccbe](https://github.com/apache/airflow/commit/e9fc6bccbedbff536bc9fcdd09001267a226420e) | 2026-02-19 | `Add 'lifecycle' field to provider.yaml schema and all providers per AIP-95 (#62190)` |
| [4045e045df](https://github.com/apache/airflow/commit/4045e045df87c8533b0f62f29134f5e611e59188) | 2026-02-09 | `AIP-99: Create common ai provider Skelton (#61561)` |
