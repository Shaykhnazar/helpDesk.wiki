# Support HelpDesk System

## Masalaning qo'yilishi
Bu proyekt har bir zamonaviy kompaniyalarda ishlatiladi.Proyektning maqsadi foydalanuvchilar tomonidan kompaniyaga yuborilgan **Online Ariza** larni qayta ishlash tizimini yaratish.

## Loyihaning asosiy foydalanuvchilari
* Kompaniya menejerlari
* Kompaniya mijozlari
## Loyihaga qo'yiladigan talablar
### Umumiy.
Talab 1.Registratsiya\Avtorizatsiya: _auth_ qismini yaratish(lekin foydalanuvchilar 2 role da bo'lishi kerak:menejer va mijoz).

Talab 2. _Foydalanuvchi_ lar mustaqil ravishda ro'yxatdan o'tishadi,lekin _Meneger_ allaqachon dastur tugatilganda ro'yxatdan o'tgan bo'lishi kerak.

Talab 3.Hamma sahifa va imkoniyatlar faqat Avtorizatsiya qilingan foydalanuvchilarga ochilishi kerak va ularning rollari bo'yicha

### Mijozlar.
Talab 4.Mijoz sifatida Login qilgandan so'ng mijoz yangi ariza yarata olishi kerak.
Talab 5.Mijoz sifatida o'zining barcha arizalarini ko'ra olishi kerak.
Talab 6.Mijoz sifatida hali yopilmagan eski arizaga (yaratishga o'xshash formada) javob bera olishi kerak.
Talab 7.Mijoz faqat 1 kunda 1 marta ariza yarata olishi kerak.
Talab 8.Mijoz ariza yaratish formasida: mavzu va xabar, fayl kiritish maydonlari "Yuborish" tugmasi bo'lishi kerak.
Talab 9.Mijoz ariza yaratganida formaga kiritgan barcha ma'lumotlari bilan _Meneger_ ning pochtasiga xabar yuborilishi kerak.
Talab 10.Mijoz istalgan paytda arizani yopa olishi kerak.
Talab 11.Mijoz arizaga javob berganida yoki uni yopganida qabul qiluvchi menegerning pochtasiga xabar jo'natilishi kerak.

### Menejerlar.
Talab 12.Menejer sifatida Login qilgandan so'ng barcha arizalarni ko'ra olishi kerak.
Talab 13.Menejer sifatida arizalarni saralay olishi kerak(ko'rilgan\ko'rilmagan, yopiq\ochiq, menejer javob bergan\ hali javob berilmagan).
Talab 14.Menejerlaning har biri ma'lumotlarni ko'ra olishi, bajarishga qabul qila olishi, javob yoza bilishi kerak.
Talab 15.Menejer arizaga javob berganida qabul qiluvchi mijozning pochtasiga xabar jo'natilishi kerak.

### Qo'shimcha.
Talab 16.Shunday imkomiyat yaratish kerakki,menejerning aniq _arizaga kira olishi_ unikal havola orqali va shu orqali menejer _avtomatik avtorizatsiya_ qilinishi kerak.
Talab 17.Qo'shimcha menejerning _Telegram_ akkauntiga yangi ariza haqida xabar jo'natilishi kerak.

