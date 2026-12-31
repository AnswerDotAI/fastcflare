# Release notes

<!-- do not remove -->

## 0.1.8

### Bug Fixes

- Import `SpecParser` from `fastspec.spec` ([#15](https://github.com/AnswerDotAI/fastcflare/pull/15)), thanks to [@jph00](https://github.com/jph00)


## 0.1.7

### Bug Fixes

- Reject token requests with no matching Cloudflare permissions ([#14](https://github.com/AnswerDotAI/fastcflare/pull/14)), thanks to [@jph00](https://github.com/jph00)


## 0.1.6

### New Features

- Publish static sites directly from Python ([#13](https://github.com/AnswerDotAI/fastcflare/pull/13)), thanks to [@jph00](https://github.com/jph00)


## 0.1.5

### Bug Fixes

- Report GraphQL errors before saving a generated schema ([#12](https://github.com/AnswerDotAI/fastcflare/pull/12)), thanks to [@jph00](https://github.com/jph00)


## 0.1.4

### Bug Fixes

- Reject empty R2 bucket selections and conflicting credentials ([#11](https://github.com/AnswerDotAI/fastcflare/pull/11)), thanks to [@jph00](https://github.com/jph00)


## 0.1.3


## 0.1.2

### New Features

- Add CfGql GraphQL client, R2 token helpers, and standard CLOUDFLARE_* env defaults ([#10](https://github.com/AnswerDotAI/fastcflare/pull/10)), thanks to [@jph00](https://github.com/jph00)


## 0.1.1

### New Features

- Ship precompiled `cf_spec`.py compact spec instead of raw openapi.json, with `build_spec` to regenerate it from Cloudflare schema ([#9](https://github.com/AnswerDotAI/fastcflare/issues/9))


## 0.1.0

### New Features

- skill ([#8](https://github.com/AnswerDotAI/fastcflare/issues/8))
- Derive API names from URL paths instead of operationIds, giving nested collision-free groups like zones.`dns_records`.list ([#7](https://github.com/AnswerDotAI/fastcflare/issues/7))


## 0.0.5

### New Features

- Convert sync API calls to async/await throughout ([#6](https://github.com/AnswerDotAI/fastcflare/issues/6))
- Use new fastspec `AttrDict` response ([#5](https://github.com/AnswerDotAI/fastcflare/pull/5)), thanks to [@KeremTurgutlu](https://github.com/KeremTurgutlu)


## 0.0.4

### New Features

- Add schema nesting support, type annotations for query params, and improved verb repr/docs ([#3](https://github.com/AnswerDotAI/fastcflare/issues/3))


## 0.0.3

### New Features

- Add `create_token` helper, improve error handling, and simplify kwargs forwarding in `_CfVerb` ([#2](https://github.com/AnswerDotAI/fastcflare/issues/2))


## 0.0.1

### Bugs Squashed

- Fix/exports ([#1](https://github.com/AnswerDotAI/fastcflare/pull/1)), thanks to [@RensDimmendaal](https://github.com/RensDimmendaal)
