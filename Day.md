REGULAR
Average Price(Weekdays):
  SELECT ROUND(AVG(`L_R_Weekdays`),2) FROM day WHERE L_R_Weekdays <> 'contact them' OR L_R_Weekdays <> 'none'
Average Price(Weekends):
  SELECT ROUND(AVG(`L_R_Weekends`),2) FROM day WHERE L_R_Weekends <> 'contact them' OR L_R_Weekends <> 'none'

PEAK
Average Price(Weekdays):
  SELECT ROUND(AVG(`L_P_Weekdays`),2) FROM day WHERE L_P_Weekdays <> 'contact them' OR L_P_Weekdays <> 'none'
Average Price(Weekends):
  SELECT ROUND(AVG(`L_P_Weekends`),2) FROM day WHERE L_P_Weekends <> 'contact them' OR L_P_Weekends <> 'none'

  Average Price(Weekends):
   SELECT (ROUND(AVG(`L_P_Weekends`),2) - ROUND(AVG(`L_R_Weekends`),2)) / (ROUND(AVG(`L_P_Weekends`),2)) FROM day WHERE (L_P_Weekends <> 'contact them' OR L_P_Weekends <> 'none') OR (L_R_Weekends <> 'contact them' OR L_R_Weekends <> 'none')


 Top up of price in peak season,
        Percentage Weekends : SELECT Round(Round((ROUND(AVG(`L_P_Weekends`),2) - ROUND(AVG(`L_R_Weekends`),2)) / (ROUND(AVG(`L_P_Weekends`),2)),2) * 100,0) FROM day WHERE (L_P_Weekends <> 'contact them' OR L_P_Weekends <> 'none') OR (L_R_Weekends <> 'contact them' OR L_R_Weekends <> 'none')
        Percentage Weekdays : SELECT Round(Round((ROUND(AVG(`L_P_Weekdays`),2) - ROUND(AVG(`L_R_Weekdays`),2)) / (ROUND(AVG(`L_P_Weekdays`),2)),2) * 100,0) FROM day WHERE (L_P_Weekdays <> 'contact them' OR L_P_Weekdays <> 'none') OR ( L_P_Weekdays <> 'contact them' OR  L_P_Weekdays <> 'none')

 COUNT
 SELECT COUNT(*) FROM day WHERE L_R_Weekdays <> 'contact them' OR L_R_Weekdays <> 'none'
 SELECT ROUND(AVG(`L_R_Weekends`),2) - ROUND(AVG(`L_R_Weekdays`),2) FROM day WHERE (L_R_Weekdays <> 'contact them' OR L_R_Weekdays <> 'none') OR (L_R_Weekends <> 'contact them' OR L_R_Weekends <> 'none')

Difference in Weekdays and Weekends - Ranging from 2k to 4k top up

Total number of Resorts listed in two or more sites:
  SELECT count(*) AS Count FROM (SELECT website FROM day GROUP BY Resorts_Name HAVING COUNT(Resorts_Name) > 1 )AS x

Percentage of resorts available in Facebook/OLX
  SELECT ROUND(COUNT(*)/(SELECT count(*) from day) * 100, 0) FROM `day` WHERE O_R_Weekdays <> 'none'
Percentage of resorts available in Facebook/OLX SELECT
  ROUND(COUNT(*)/(SELECT count(*) from day) * 100, 0) FROM `day` WHERE B_R_Weekdays <> 'none'


Percentage with none in OLX/Facebook
  SELECT ROUND(COUNT(*)/(SELECT count(*) from day) * 100, 0) FROM `day` WHERE O_R_Weekdays = 'none'
Percentage with none in Booking
  SELECT ROUND(COUNT(*)/(SELECT count(*) from day) * 100, 0) FROM `day` WHERE B_R_Weekdays = 'none'

Percentage with contact us in OLX/Facebook
  SELECT ROUND(COUNT(*)/(SELECT count(*) from day) * 100, 0) FROM `day` WHERE O_R_Weekdays = 'contact them'
Percentage with contact us in Booking
  SELECT ROUND(COUNT(*)/(SELECT count(*) from day) * 100, 0) FROM `day` WHERE B_R_Weekdays = 'contact them'

Percentage with contact us in OLX/Facebook
  SELECT ROUND(COUNT(*)/(SELECT count(*) from day) * 100, 0) FROM `day` WHERE O_R_Weekdays <> 'contact them' OR O_R_Weekdays <> 'none'
Percentage with contact us in Booking
  SELECT ROUND(COUNT(*)/(SELECT count(*) from day) * 100, 0) FROM `day` WHERE B_R_Weekdays <> 'contact them' OR B_R_Weekdays <> 'none'

Number of listed resorts:
SELECT website, SUM(yey) FROM (SELECT website,COUNT(*) as yey FROM day GROUP BY website UNION SELECT website,COUNT(*) from `day` GROUP BY website) q GROUP BY website

MINIMUM PRICE day REG
SELECT MIN(x.a) FROM ( SELECT `O_R_Weekdays` a FROM day UNION SELECT `O_R_Weekends` a FROM day UNION SELECT `L_R_Weekdays` a FROM day UNION SELECT `L_R_Weekends` a FROM day UNION SELECT `B_R_Weekdays` a FROM day UNION SELECT `B_R_Weekends` a FROM day ) x GROUP BY a HAVING MIN(x.a) > 1 LIMIT 1
MAX PRICE REG
SELECT MAX(x.a) FROM ( SELECT `O_R_Weekdays` a FROM day UNION SELECT `O_R_Weekends` a FROM day UNION SELECT `L_R_Weekdays` a FROM day UNION SELECT `L_R_Weekends` a FROM day UNION SELECT `B_R_Weekdays` a FROM day UNION SELECT `B_R_Weekends` a FROM day ) x

MAX PEAK whole day
SELECT MAX(x.a) FROM ( SELECT `O_P_Weekdays` a FROM day UNION SELECT `O_P_Weekends` a FROM day UNION SELECT `L_P_Weekdays` a FROM day UNION SELECT `L_P_Weekends` a FROM day UNION SELECT `B_P_Weekdays` a FROM day UNION SELECT `B_P_Weekends` a FROM day ) x

MIN Peak day
SELECT MIN(x.a) FROM ( SELECT `O_P_Weekdays` a FROM day UNION SELECT `O_P_Weekends` a FROM day UNION SELECT `L_P_Weekdays` a FROM day UNION SELECT `L_P_Weekends` a FROM day UNION SELECT `B_P_Weekdays` a FROM day UNION SELECT `B_P_Weekends` a FROM day ) x GROUP BY a HAVING MIN(x.a) > 1 LIMIT 1
