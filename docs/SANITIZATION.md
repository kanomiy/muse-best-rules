# Sanitization checklist / 脱敏核查清单

This checklist is run in full before every release of this repository. Every box must pass; a single hit blocks the release.

本清单在每次发布前全量重跑，任一项不通过即阻断发布。

- [ ] Search the full text for real personal names, aliases, family-member references, and identifying date combinations — no hits
      全文检索真实姓名、别名、家庭成员称谓与可识别的日期组合——无命中
- [ ] Search for place names finer than country level: districts, streets, buildings, stations — no hits
      全文检索细至区、街道、建筑、站点级的地名——无命中
- [ ] Search for employers, clients, projects, and internal system names — no hits
      全文检索雇主、客户、项目与内部系统名称——无命中
- [ ] Search for anything shaped like an IP address, hostname, port number, or private network segment — no hits
      全文检索一切 IP 地址、主机名、端口号、内网网段样式的字符串——无命中
- [ ] Search for real amounts: balances, holdings, quotas, prices actually paid — no hits (illustrative numbers must be labelled as examples)
      全文检索真实金额、余额、持仓、额度——无命中（示例数字须明确标注为示例）
- [ ] Search for account names, email addresses, order numbers, and similar identifiers — no hits
      全文检索账号名、邮箱地址、订单与编号类标识——无命中
- [ ] Review every case example individually: the real event's time, parties, and outcome cannot be reconstructed from it
      案例逐个核对：无法由案例反推出真实事件的时间、对象与结果
- [ ] Adopted rules are marked as adopted; third-party content is not included, only linked
      采纳条目已标注来源类型；第三方内容未收录、只有链接
- [ ] New material is classified (publishable / needs rewriting / never publish) before drafting; the never-publish class appears as category names only, with no content
      新增材料先分类再起草；永不公开类只有类别名、无内容
- [ ] A reader who did not take part in drafting reads the whole release once, hunting specifically for combinations of harmless-looking details that could be cross-referenced
      由未参与起草的一方独立通读一遍，专找「看着无害但可交叉反推」的组合信息
