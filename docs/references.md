# References

## Datasets

| Source | Intended use |
|---|---|
| SECOP II (Colombian public procurement) | Data pipelines |
| ADRES (Colombian health system resources) | Data pipelines |
| Healthcare documentation | Knowledge engine test collection |
| Public procurement contracts | Knowledge engine test collection |
| Public or synthetic insurance documents | First `ai-evals` reference implementation |

The original plan also mentions "other sources identified previously" for data pipelines without naming them. Add them here when they are confirmed.

## Technical documentation

- [Redis: scripting with Lua](https://redis.io/docs/latest/develop/programmability/eval-intro/)
- [Redis: cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- [Pandoc: Lua filters](https://pandoc.org/lua-filters.html)

## Illustrations from the original plan

These third-party images accompanied the original plan as visual inspiration. They are linked rather than embedded because their licensing is unknown and the links may expire. The diagrams in this repository are original and do not depend on them.

| Topic | Image |
|---|---|
| AI evaluation | [What is Azure AI Foundry? (Norrin)](https://images.openai.com/static-rsc-4/iASsQbVZg2t8XM_AKarWrpqbwrVtpEFVIwkL2uEcyHZFeYv1h2TQb3ELvlFwhZdpP4Xef9TUSs0U8eVUpUlWg-9YHivG9xEUsc8-sn6zW9_2V0bwtkcvjrUiJPD-j3NKdzISB8J7OSIKjRdDdMdr_oMl9fsd8MXPMfj-FVR5FlE?purpose=inline) |
| Agent orchestration | [Best AI Agent Frameworks in 2026: LangGraph vs CrewAI vs AutoGen & More (MortalApps)](https://images.openai.com/static-rsc-4/Z1uopBvoIV8r8j0Dr61hhWjCx4BrgJFDO9azr7DXHyIQutVxAK7ERjU_tVmVH7Qu0SE37KdWVf1THhr9HbJ_s5xbC4xw1o4LIfTegWCQ97wzJuph5uZs8eRQlNSrZIB0FXExhNuuHM7ja6eYlpZ-f2qHTe1tnPQYCsTyA1KMpGo?purpose=inline) |
| Knowledge retrieval | [Designing Production-Grade RAG Architecture with SingleStore (Pavan Belagatti, LinkedIn)](https://images.openai.com/static-rsc-4/9gAUPeIEakgbI_2vqPCgwSLTgHbyufAlulizG9a0cMgL-EYTvF5c4Rehw1HdxzEXUqT_3ywgtBpDr78A_syLOgegFd_Jlp7c1O3EGWOtJvhxq33uWF6pxL3dpYrz6kWy8iZWfLn0_N4bIwPTogHU1C-BU1IE3QrArrmpmXmvkMg?purpose=inline) |
| MCP security | [When AI Tools Turn Against You: Operationalizing MCP Server Security with the Splunk MCP TA (Splunk)](https://images.openai.com/static-rsc-4/oaHbLWjGu8DaWKsX_lKOr-wnpfA4FJjiGxK6Xk2qHPIWqWXWoM0epxnZYegCUxd5eiXcdUGir43hvVXPiQXFCLcqCOndPJU0WYOKzQy8uPzvTjQIUbDmD6UXQcHLJfnUaV-ACu7yn1fFtDx9sYEwXCFKFYcYJQu8O3XfGaQOshw?purpose=inline) |
| Observability | [OpenTelemetry and Grafana Labs: What's new and what's next (Grafana Labs)](https://images.openai.com/static-rsc-4/SWcqppP-KVvwaQ1joIFlLqYZiPDf2ypCZCZo2kySM2ui7T0_FYo1mX6TW3yrIV5gg7uGBM8f2qYUXwZ9fVNGh1C3_aSnfbBKMGarHu9bAF24tCfFXPPSf2bLWtcg8osXgWRCjDzpQVVUNwyz9tMCOFlBgtVI4RrPVynUeiZznwM?purpose=inline) |
| Data engineering | [Building a Modern ELT Pipeline with dbt, Snowflake & Airflow (Shreyas Karle, Medium)](https://images.openai.com/static-rsc-4/ZNtUcuAInI6He9o1vpRL0zrYYQklebqWrQRTS3r2C-tk8E8no1MRJbP_twGB07bDINoGN5fLU4jt3xzNmk3wanRVO0XFaGd-mSvpiOVWm6vzRV7yR8sWmGhr3fFpvUtB7hqqKh95mMrj3sb9KJAViNvC2cTC8Olqb_0T2FDQDe0?purpose=inline) |
| Healthcare application | [Making sense of unstructured documents: Using Reducto parsing with Elasticsearch (Elasticsearch Labs)](https://images.openai.com/static-rsc-4/QcynTCKbT-P-vg9CZUwI0uYM_XaW8bygnC-ipoyfBZeR8ePTFRwo1LgMjz5TJo6aL99T8ntsY6Dc6zooP5yNgBtjXy6VOttPl5z0RLnnl1Gtdp8uEuvIGIKQx3d68eM7-XiCSBoOmsZDAohcm9HfewAGq-dxw14MOharmZAZDSU?purpose=inline) |
| Factoring application | [How AI is Reshaping Invoice Financing: From Risk to Competitive Advantage](https://images.openai.com/static-rsc-4/kDsgQ6tn2nq5Q617-8AOaAW4hpoU7a0TAfCrmblY63vlX9VOZ9i7l8aIQZZ-KVpTvenJm4-dT2vmTcBdwLPoLmwsMa_RDsurx-k9wdSRI62u0q0x8kV9AqNpmxU4AOi0LfFwqInChePxrNBRXlfjbJdBDCZMhNZC5W9ZCOQGqUs?purpose=inline) |
| Finance application | [Netflix Financial Analysis (Hryshikesh Dihingia)](https://images.openai.com/static-rsc-4/9ur13f0muU433vDkNKklScUA1JcfHZ1ReBTg6B3hEGNaEGcBD2AhGlHzNQrb3mK5mZiF_rWn8Lr2Uiz8zo5JZp3gejcGxNbuG1KDdL-41qEnouRnrB5KtoiFd7ONa4I2WFTptrbiTpUfPSLUMMgVmt_2M0RyaLo6Igq5ZAJQVJw?purpose=inline) |
