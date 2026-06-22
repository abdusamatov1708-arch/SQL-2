# SQL-2
SELECT * FROM talabalar WHERE yonalish = 'Dasturlash';
SELECT * FROM talabalar WHERE ball > 80;
SELECT * FROM talabalar WHERE yosh BETWEEN 20 AND 22;
SELECT * FROM talabalar WHERE yonalish IN ('Kiberxavfsizlik', 'Sun''iy intellekt');
SELECT * FROM talabalar WHERE familiya LIKE 'A%';
SELECT * FROM talabalar
WHERE (yonalish = 'Dasturlash' OR yonalish = 'Sun''iy intellekt')
  AND ball > 90;
SELECT * FROM talabalar WHERE ism LIKE 'jasur';
SELECT * FROM talabalar WHERE ism ILIKE 'jasur';
SELECT * FROM talabalar WHERE yosh = NULL;
SELECT * FROM talabalar WHERE yosh IS NULL;
SELECT ism, familiya, ball, (ball + 5) AS bonusli_ball
FROM talabalar
WHERE (ball + 5) > 80;
