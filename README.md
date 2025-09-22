# Find-out-the-discount--Beginner-projects
dynamic project - Find out the discount -Beginner projects

import 'dart:io';

void main() {
  print("enter price:");
  // ناخد السعر من المستخدم
  double price = double.parse(stdin.readLineSync()!);

  double discount = 0; // هنا هنخزن نسبة الخصم
  double finalPrice = 0; // السعر بعد الخصم

  if (price >= 100) {
    discount = 20; // الخصم 20%
  } else if (price >= 50) {
    discount = 10; // الخصم 10%
  } else {
    discount = 0; // مفيش خصم
  }

  // نحسب السعر بعد الخصم
  finalPrice = price - (price * discount / 100);

  print("Original price: $price");
  print("Discount rate: $discount%");
  print("Final price after discount: $finalPrice");
}
