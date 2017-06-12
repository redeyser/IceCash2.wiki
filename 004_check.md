# Обработка чека
## Чек
ТЧек может быть теку
## Объект чека chIceCash
Можно разделить обработку чека на внутреннюю (стандартную) и внешнюю (дополнительную). Внешняя обработка это, например Акции. Акции это условия к бработке чека перед его расчетом и сам алгоритм обработки. Теоретически можно выполнять и постобработку, но как показала практика это вызывает слишком много коллизий. Поэтому, я делал только предобработку чека. То есть расчет чека, в итоге, ведется стандартным алгоритмом, реализованном в методе chIceCash._docalc() chIceCash.py (объект chIceCash). А вот пре/пост добработка чека вызывается в соответствующих методах.

    def _before_calc(self):
        if self.isactions:
            return self.actions._do_before_calc(self)
        return True 
                 
    def _after_calc(self):
        if self.isactions:
            return self.actions._do_after_calc(self)
        return True 

Объект chIceCash,  это объект работающий с чеком. Он создается в основном модуле dIceCash тогда, когда это необходимо. Экземпляру создаваемого объекта chIceCash передается ссылка на объект данных в обязательном порядке, остальное по надобности. Внутри объекта создается объект акций и происходит чтение текущих акций.

    def __init__(self,db,iduser):
        self.iduser = iduser
        self.idcheck=CURR
        self.db = db
        self.actions=Actions(db)
        self.isactions=self.actions._read()

Два самых больших метода объекта чека, это печать чека и расчет чека.

    def _print_check(self,fiscal,nal,bnal,sdacha,ncheck):
        ...

    def _calc(self):
        self._docalc()
        if self.check_type!=CH_SALE:
            return
        if self._before_calc():
            self._docalc()
        self._after_calc()

    def _docalc(self):
        ...

Метод _docalc обернут в метод _calc, который исключает какую-либо пре/пост обработку, если чек не продажа, а возврат. Есль еще возможность написать дополнительную внутреннюю предобработку чека, которая оформлена пустым методом в объекте и вызывается в начале расчета чека.

    def us_before_calc(self):
        pass

    def _docalc(self):
        ...
        self._pos_read()
        self.us_before_calc()

Есть еще метод, вызывающийся сразу после чтения чека из БД в методе _docalc. В этом методе можно жестко прописать, что необходимо делать с позициями чека. Обратите внимание, в исходниках сейчас так и прописано! Поэтому, если вас это поведение не устраивает, просто сотрите его содержимое (замените на pass)

    def us_before_calc_pos(self,pos):
        def addp(p,c):
            if p['mark'].find(c)==-1:
                p['mark']+=c
        try:
            if pos['p_alco']!=0:
                addp(pos,MARK_ALCO)
            if pos['p_minprice']!=0 or pos['p_maxprice']!=0:
                addp(pos,MARK_MINPRICE)
            if pos['p_max_skid']!=0:
                addp(pos,MARK_MAXSKID)
            if pos['p_section'] in [2]:
                addp(pos,MARK_DENY_BONUS)
            if pos['p_section'] in [3]:
                addp(pos,MARK_DENY_DISCOUNT)
        except:
            pass
        finally:
            return pos

