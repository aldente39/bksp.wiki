Syntax
=====

.. sourcecode:: c

    int dbicgstabl(dspmat *A, double *b, int l, double tol, int max_iter, double *x);

Description
=====
線形方程式Ax=bをBiCGSTAB(l)法を用いて解きます．
この解法は非対称の疎行列向けのものとなっています．

現在はdoubleにのみ対応しており，前処理には未対応です．

Input Parameters
=====

* dspmat *A
 係数行列
* double *b
 右辺ベクトルの配列
* int l
 パラメータ．l=1のときにはこの解法はBiCGSTAB法と数学的に等価になります．lの値を大きくすると収束性が向上することが多いですが，計算量は増大していきます．
* double tol
 これを下回ったときに解法が収束したと見なす残差ノルム
* int max_iter
 最大反復回数
* double *x
 初期近似解の配列

Output Parameters
=====

* double *x
 最終的な近似解の配列．初期近似解の配列に格納されます．

Return Value
=====

* n > 0
 解法が収束したことを表し，収束までの反復回数を返します．
* n = -1
 最大反復回数まで反復を繰り返しても解法が収束しなかったことを表します．

References
=====
`G. L. G. Sleijpen and D. R. Fokkema, BiCGSTAB(ℓ) for linear equations involving unsymmetric matrices with complex spectrum, Electron. Trans. Numer. Anal., 1 (1993), 11–32. <http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.42.9166>`_