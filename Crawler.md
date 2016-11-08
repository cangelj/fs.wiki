# json数据结构

     * organizeType: 机构类别（1:银行,2:券商, 3:理财公司...)
     * organizeNo:机构号
     * organizeName:机构名(交行bocom)
     * productNo:产品编号,
     * productName:产品名,
     * prductType:产品类别(如股票，货币，混合),
     * productStyle:产品类型(固定收益，浮动收益，保本等),
     * customerLevel:客户级别,
     * startAmount:起始金额,
     * currency:币种,
     * riskLevel:风险等级,
     * earningRate:预期收益率,
     * productRegion:限售地区,
     * startDate:发售起始日,
     * endDate:发售截止日,
     * expireDate:产品到期日,
     * productTerm:产品期限,
     * productUrl:产品url


## 已获取数据

1. 交通银行(抓取app.js，返回bocom.json)

   organizeType:1

   organizeNo:5

   organizeName:bocom

2. 招商银行(抓取cmb.js，返回cmb.json)

   organizeType:1

   organizeNo:6

   organizeName:cmb


# 数据库 Mongodb

##抓取数据写库：

写入地址：localhost:27017

写入数据库：crawler

写入对象：datacollection

代码：

`var db = monk('localhost:27017/crawler');`

`var collection = db.get('datacollection');`

##数据库查询

1./usr/local/mongodb/bin下执行./mongod --dbpath data/ --logpath logs/mongodb.log

2.另开终端/usr/local/mongodb/bin下执行./mongo，然后use crawler，再操作datacollection，如db.datacollection.count()
