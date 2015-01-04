```
  +-------------------+
0 | m_cbFunction      |   +0
  +-------------------+
1 | m_classd          |   +4
  +-------------------+
2 | m_cookie          |   +8
  +-------------------+
3 | m_frob            |   +12
  +-------------------+
  |                   |   +16
  |  ... code ...     |
  |                   |
  +-------------------+
  | padding 4         |
  +-------------------+
  | ... annots ...    |
  +-------------------+
  | ... gcmap ...     | for compatibility to Evita Common Lisp
  +-------------------+
  | desc.m_ofsGcMap   |
  | desc.m_ofsAnnot   |
  | desc.m_cbCode     |
  | desc.m_nFrame     |
  +-------------------+
```
