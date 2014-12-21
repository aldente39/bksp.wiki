.. _dmat_create:

dmat_create
=====

Syntax
-----

.. sourcecode:: c

    dmat *dmat_create(int m, int n);

Description
-----

密行列を生成し，構造体dmatのポインタを返します．要素は列優先で格納されます．

Input Parameters
-----

* int m
 生成する行列の行数．

* int n
 生成する行列の列数．


.. _dmat_get:

dmat_get
=====

Syntax
-----

.. sourcecode:: c

    double dmat_get(dmat *mat, int m, int n);

Description
-----

密行列から指定した位置の要素を取得します．

Input Parameters
-----

* dmat *mat
 要素を取り出したい行列．

* int m
 行列の行番号．

* int n
 行列の列番号．


.. _dmat_set:

dmat_set
=====

Syntax
-----

.. sourcecode:: c

    int dmat_set(dmat *mat, int m, int n, double num);

Description
-----

密行列に要素を格納します．成功すると0が返ります．

Input Parameters
-----

* dmat *mat
 要素を格納したい行列．

* int m
 行列の行番号．

* int n
 行列の列番号．

* double num
 格納する値．


.. _dspmat_colseize:

dspmat_colsize
=====

Syntax
-----

.. sourcecode:: c

    double dspmat_colsize(dspmat *mat);

Description
-----

疎行列の列数を取得します．

Input Parameters
-----

* dspmat *mat
 対象とする疎行列．


.. _dspmat_rowsize:

dspmat_rowsize
=====

Syntax
-----

.. sourcecode:: c

    double dspmat_rowsize(dspmat *mat);

Description
-----

疎行列の行数を取得します．

Input Parameters
-----

* dspmat *mat
 対象とする疎行列．


.. _read_matrix_market:

read_matrix_market
=====

Syntax
-----

.. sourcecode:: c

    dspmat *read_matrix_market(char *filename);

Description
-----

matrix market形式のファイルを読み込み，疎行列を生成します．CSR型式で格納されます．

Input Parameters
-----

* char *filename
 matrixmarket形式のファイル名．
