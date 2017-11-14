# Requêtes Pour récupérer juste les produits Cdiscount qui ont une quantité > 5 
# executer la requete sous Catalogue >> Cdiscount catalog
 
SELECT distinct gnx.codpro as sku, gnx.nompro, stockbk, cps.frontQuantity as stockfrt, gnx.typpro, pr.SalePrice 
from OPENQUERY([GNX-DB], 'select dsk.codpro, pro.nompro, pro.typpro, pro.codblocage, (dsk.c01 + dsk.c06 - dsk.c02 - dsk.c03 - dsk.c13) as stockbk from dsk
join pro on pro.codpro = dsk.codpro and dsk.sigdep = pro.sigdep and pro.codsoc = dsk.codsoc
where (dsk.c01 + dsk.c06 - dsk.c02 - dsk.c03 - dsk.c13)  > 5
and pro.codblocage = '' ''
and pro.SIGDEP = ''CES''  --//Entrepot (CES, MIT, AGE, EA3, EA1, DIR ...)
and pro.typpro like ''T%'' --//Type de produit
and rownum < 1000') gnx
join cds_product cp on cp.ProductId = gnx.codpro
join cds_productStocks cps on cp.ProductId = cps.ProductId
join cds_ProductPrices pr on cp.ProductId = pr.ProductId
where 0=0
and cps.frontQuantity > 5
and cp.InstanceState = 1
and cp.NumberOfSellersMP=0 
and cp.CatalogId=1  
Requêtes Pour récupérer les produits MP qui ont une quantité > 5 
Executé la requete sous instance OFFERS
select sws.remainingquantity, sws.quantity, oo.productid , oo.Comments, ss.StockOwnerCode, oo.sellerid, ss.Brand, oo.Price from cds_offer_offer oo (nolock)
inner join cds_offer_offer_stock oos (nolock)
on oo.offerid = oos.offerid
inner join cds_stock_warehouse_stock sws (nolock)
on oos.stockid = sws.stockid
inner join cds_seller_seller ss (nolock)
on oo.sellerid = ss.sellerid
where 0=0
and sws.Quantity >5
and oo.SupplyMode = 0 --/non fulfillement/
and oo.SellerId!=0
