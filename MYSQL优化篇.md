CREATE VIEW VIEW_P2P_RISK_PAPER(id,title,name1,draw_time,version,state,audit_time,publish_time,pexplain)
 AS SELECT prp.id,prp.paper_title,su.login_name,prp.draw_time,prp.paper_version,prp.paper_state,prp.audit_time,prp.publish_time,prp.paper_explain
 FROM p2p_risk_paper prp left join sys_user su on prp.user_id = su.id
 
 select * from VIEW_P2P_RISK_PAPER;
 
 desc p2p_account;
 desc p2p_reg_user_certify;
 select * from p2p_reg_user_certify;
 #查询根据个人编号,姓名,身份认证状态,身份证号,银行卡认证状态
 CREATE INDEX idx_reg_query_info ON p2p_reg_user_certify(user_id);
 CREATE INDEX idx_account_query_info ON p2p_account(user_id);
 
 DROP INDEX idx_reg_query_info ON p2p_reg_user_certify;
 drop INDEX	idx_account_query_info ON p2p_account;
 explain SELECT UUID(),certify.id,certify.real_name,certify.id_number,
 CASE 
	WHEN certify.audit_state = 1 THEN '成功' 
	WHEN certify.audit_state = 2 THEN '失败'
	ELSE '待审核'
 END,account.bank_name
 FROM dagongp2p.p2p_reg_user_certify certify
 LEFT JOIN dagongp2p.p2p_account account
 ON certify.user_id !=null AND certify.user_id =account.user_id
 WHERE certify.user_id='DGE000056';
 
  
#查询根据个人编号
SELECT * 
FROM p2p_reg_user_certify
WHERE p2p_reg_user_certify.id like concat("%",'1',"%");

#查询根据个人姓名SELECT *
DROP INDEX idx_certify_name ON p2p_reg_user_certify;
CREATE INDEX idx_certify_name ON p2p_reg_user_certify(update_date,real_name);
EXPLAIN SELECT *
FROM p2p_reg_user_certify
WHERE p2p_reg_user_certify.real_name like concat("%",'张',"%")
ORDER BY p2p_reg_user_certify.update_date;

#模糊查询的优化
EXPLAIN SELECT *
FROM p2p_reg_user_certify certify
WHERE locate("张",certify.real_name) > 0




