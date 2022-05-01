Order Data Model.
There are three main entities involved in the order data model, the order_header, order_part and the order_item. the order_part table has reference to the party table for the customer_party_id and the order_item table has reference to the product table for the product_id field.

Insert statements

```sql
insert into order_header(order_id,order_name,placed_date,status_id,currency_uom_id,sales_channel_enum_id,grand_total) 
values('10001','Sample Order','2022-04-25','OrderPlaced','USD','ScWeb','100');
```

```sql
insert into order_part(order_id,order_part_seq_id,part_name,status_id,customer_party_id,shipment_method_enum_id,facility_id,part_total) 
values('10001','01','sample part1','OrderPlaced','JanviTalreja','ShMthGround','_NA_','100');
```

```sql
insert into order_item(order_id,order_item_seq_id,order_part_seq_id,product_id,item_description,quantity,unit_amount) 
values('10001','01','01','101','This is demo product 1','1','100');
```

