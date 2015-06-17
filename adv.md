    # -*- coding: utf-8 -*-

    from datetime import datetime

    from athena.libs.fs.fs import fs
    from athena.libs.db.store import db
    from athena.libs.cache import mc, cache
    from athena.models.props import Props
    from .consts import (ADV_STATUS, ADV_TAIL_LINK, ADV_HTML_TEMPLATE,
                         ADV_STYLE)

    _ADV_CACHE_PREFIX = 'adv:'
    ADV_CACHE_KEY = _ADV_CACHE_PREFIX + '%s'
    ADV_IDS_BY_POSITON_AND_STATUS_CACHE_KEY = (_ADV_CACHE_PREFIX + 'by:'
                                           'positon:%s:status:%s')


    class Advertisement(object):
        PRODUCT = 'advertisement'
        props = Props(database=PRODUCT)

        img = props.item('img', '')
        link = props.item('link', '')

    def __init__(self, id, position, status, create_time,
                 update_time):
        self.id = str(id)
        self.position = position
        self.status = status
        self.create_time = create_time
        self.update_time = update_time

    def __repr__(self):
        return '<Advertisement id=%s, positon=%s>' % (
            self.id, self.position
        )

    def __getattr__(self, name):
        if name.startswith('__') and name.endswith('__'):
            return super(Advertisement, self).__getattr__(name)
        elif name == 'html':
            return self.get_html()

    @props.uuidgetter
    def uuid(self):
        return 'advertisement:%s' % self.id

    @classmethod
    @cache(ADV_CACHE_KEY % '{id}')
    def get(cls, id):
        r = db.execute('select id, position, status, create_time, '
                       'update_time from advertisement where '
                       'id=%s', (id,))
        return cls(*r[0]) if r else None

    @classmethod
    def gets(cls, ids):
        cached = mc.get_multi([ADV_CACHE_KEY % id for id in ids])
        return [cached.get(ADV_CACHE_KEY % id) or cls.get(id) for id in ids]

    def get_link(self):
        return '%s%s' % (self.link, ADV_TAIL_LINK.get(self.position))

    def get_img(self):
        return fs.get_url(self.img, style=ADV_STYLE.get(self.position))

    def get_html(self):
        return ADV_HTML_TEMPLATE % (self.get_link(), self.get_img())

    @classmethod
    @cache(ADV_IDS_BY_POSITON_AND_STATUS_CACHE_KEY % (
           '{position}', '{status}'
           ))
    def _get_ids_by_position_and_status(cls, position, status):
        rs = db.execute('select id from advertisement where '
                        'position=%s and status=%s order by id '
                        'desc', (position, status))
        return [str(id) for (id,) in rs] if rs else []

    @classmethod
    def gets_by_position_and_status(cls, position, status):
        ids = cls._get_ids_by_position_and_status(position, status)
        return cls.gets(ids)

    @classmethod
    def gets_by_position(cls, position):
        ids = cls._get_ids_by_position_and_status(position,
                                                  status=ADV_STATUS.NORMAL)
        return cls.gets(ids)

    @classmethod
    def add(cls, position, img, link):
        id = db.execute('insert into advertisement '
                        '(position, create_time) '
                        'values (%s, %s)',
                        (position, datetime.now()))
        if id:
            db.commit()
            advertisement = cls.get(id)
            advertisement.img = img
            advertisement.link = link
            advertisement._clear_cache()
            return advertisement

    def update(self, img, link):
        updated = False
        if img != self.img:
            self.img = img
            updated = True
        if link != self.link:
            self.link = link
            updated = True
        if updated:
            db.execute('update advertisement set update_time=%s '
                       'where id=%s', (datetime.now(), self.id))
            db.commit()
            self._clear_cache()

    def delete(self):
        self._update_status(ADV_STATUS.DELETED)

    def erase(self):
        '''从数据库里永久删除数据，请小心使用此方法'''
        db.execute('delete from advertisement where id=%s', (self.id,))
        db.commit()
        self._clear_cache()

    def _update_status(self, status):
        db.execute('update advertisement set status=%s where id=%s',
                   (status, self.id))
        db.commit()
        self._clear_cache()

    def _clear_cache(self):
        keys = []
        keys.append(ADV_CACHE_KEY % self.id)
        for k, v in ADV_STATUS.items():
            keys.append(ADV_IDS_BY_POSITON_AND_STATUS_CACHE_KEY %
                        (self.position, v))
        mc.delete_multi(keys)
