# 美国线特价船期价格展示页
## 使用说明
1. 更新价格：直接修改 price-data.json 文件中的数据即可
2. 字段说明：
   - lastUpdate: 最后更新日期（格式：YYYY-MM-DD）
   - shipCompany: 船公司
   - departurePort: 起运港
   - destinationPort: 目的港
   - closeDate: 截关日
   - sailDate: 开船日
   - deliveryTime: 时效（天）
   - specialPrice: 特价（USD）
   - validUntil: 价格有效期至
   - remark: 备注（可选）

## 部署方式
1. 将3个文件上传到你的服务器根目录
2. 访问 http://你的服务器IP/index.html 即可
3. 每周更新 price-data.json 文件即可实时同步价格