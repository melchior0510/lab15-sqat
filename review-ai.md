# AI review — PR #1 (multiply, divide)

Хэрэгсэл: Claude. Шалгасан зүйл: PR #1-ийн Calculator.java, CalculatorTest.java-ийн өөрчлөлт.

| # | Олдвор | Чиглэл |
|---|---|---|
| 1 | `multiply` их утгад int хэтрэлт (overflow) чимээгүй гарна | Зөв байдал |
| 2 | `divide(Integer.MIN_VALUE, -1)` нь `Integer.MIN_VALUE` буцаана | Зөв байдал |
| 3 | `divide`-ийн Javadoc бутархай хэсэг 0 руу таслагддагийг хэлээгүй | Уншигдах байдал |
| 4 | Хязгаарын утгын (MAX_VALUE, MIN_VALUE) тест алга | Тестүүд |
