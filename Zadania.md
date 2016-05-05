### **Zadanie 1.**
Zdarza się że poszczególne promocje są bardzo popularne. W związku z tym chcielibyśmy mieć możliwość ustawienia limitu na daną promocję, tak by tylko X pierwszych odwiedzających mogło ją otrzymać. Dzięki temu zmniejszymy koszty wydawania promocji przy braku lub z bardzo małym spadkiem odwiedzin.

Wymagane rozszerzenie klas
* Promotion
* PromotionDraft
* PromotionController
* ApplyPromotionWhenMovieWatched



### **Zadanie 2.**
Gdy limit na promocji zostanie osiągnięty, edytor powinien zostać powiadomiony mailem i smsem o tym fakcie.


`INotificationQueue`pozwala na kolejkowanie powiadomień