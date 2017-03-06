# Акции
## Объект чека chIceCash
Акции это условия к бработке чека перед его расчетом и сам алгоритм обработки. Теоретически можно выполнять и постобработку, но как показала практика это вызывает слишком много коллизий. Поэтому, я делал только предобработку чека. То есть расчет чека, в итоге, ведется стандартным алгоритмом, реализованном в методе chIceCash._docalc() chIceCash.py (объект chIceCash). А вот пре/пост добработка чека вызывается в соответствующих методах.

    def _before_calc(self):
        if self.isactions:
            return self.actions._do_before_calc(self)
        return True 
                 
    def _after_calc(self):
        if self.isactions:
            return self.actions._do_after_calc(self)
        return True 

Объект chIceCash,  это объект работающий с чеком. Он создается в основном модуле dIceCash тогда, когда это необъодимо. Экземпляру создаваемого объекта chIceCash передается ссылка на объект данных в обязательном порядке, остальное по надобности. Внутри объекта создается объект акций и происходит чтение текущих акций.

    def __init__(self,db,iduser):
        self.iduser = iduser
        self.idcheck=CURR
        self.db = db
        self.actions=Actions(db)
        self.isactions=self.actions._read()


