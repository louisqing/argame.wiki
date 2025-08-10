# 下架状态
* 如果类型已经下架了，如果是订单跳转过来，默认就展示下架
<img width="336" height="347" alt="image" src="https://github.com/user-attachments/assets/8b0397b5-b16d-4d9e-87d8-270843f677a7" />

# 可交易和不可以交易状态
* 平台交易玩法分 涨跌、现货、合约。其中目前只开发涨跌，其余待定
* 数据时区统一采用tradingview 时区
* 图表具体看如何实现
`https://echarts.apache.org/`
* 详情 
<img width="329" height="221" alt="image" src="https://github.com/user-attachments/assets/f535ff37-8765-4163-ac2a-bf0c09173fb5" />

* 收藏 和取消收藏
* 交易界面实时图表展示，折线图、柱状图、k线待定，具体看爬虫数据抓到
* 用户输入交易可以选择投注时间是多久、输入金额不能大于账户余额、收益根据 扣除手续费 + 赔率计算得到 本金也要加上去哦，本金是要扣除手续费的
`
投注100 赔率0.9 手续费 1%
收益 = 100 - （100*1%） + 100 - （100*1%）* 0.9 
`
* 用户投注可以选择快捷方式
* 投注成功需要弹出框提示一下
* 休市 不可以投注
* 进行中和已完成 红色表示输，绿色表示赢
* 具体点杀逻辑，需要技术出相关方案。待定
<img width="1200" height="180" alt="image" src="https://github.com/user-attachments/assets/7c9606ce-bc93-44e5-9081-8085818411a0" />
<img width="1400" height="164" alt="image" src="https://github.com/user-attachments/assets/9580e94e-6469-4489-8002-6a5739dd029e" />
<img width="333" height="662" alt="image" src="https://github.com/user-attachments/assets/4a9800a3-78c7-475e-83cc-22dcbfe0c7a1" />


