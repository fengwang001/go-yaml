# go-yaml — task-go-yaml-021 复现环境

## 题目信息
- sample_id: bugfix_go_yaml_021
- bug_id: 50b37c1cb0ab062ce6e00326c6f08e79aca81c0e
- task_type: bugfix

## Bug 描述
在 YAML 流式解码时，当第一个文档只包含注释没有实际内容时，CommentMap 会累积前面文档的注释，导致后续文档的注释映射错误。

## 复现
```bash
docker build --platform linux/amd64 -f go-yaml.Dockerfile -t go-yaml-021 .
docker run -it go-yaml-021:latest
go test -v -run=^TestStreamDecodingWithComment$ .
# 预期：FAIL
```
