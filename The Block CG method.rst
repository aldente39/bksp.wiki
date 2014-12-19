Syntax
=====

.. sourcecode:: c

    int bksp_dcg(dspmat *A, dmat *b, double tol, int max_iter, dmat *x);

Description
=====
線形方程式AX=BをBlock CG法を用いて解きます．
この解法は対称の疎行列向けのものとなっています．

現在はdoubleにのみ対応しており，前処理には未対応です．

Input Parameters
=====

* dspmat *A
 係数行列
* dmat *b
 右辺複数ベクトルから成る行列
* double tol
 これを下回ったときに解法が収束したと見なす残差ノルム
* int max_iter
 最大反復回数
* dmat *x
 初期近似解の行列

Output Parameters
=====

* dmat *x
 最終的な近似解の行列．初期近似解の行列に格納されます．

Return Value
=====

* n > 0
 解法が収束したことを表し，収束までの反復回数を返します．
* n = -1
 最大反復回数まで反復を繰り返しても解法が収束しなかったことを表します．
* n = -4
 対称行列以外の疎行列を渡したことを表します．

References
=====

`A. A. Dubrulle, Retooling the method of block conjugate gradients, Elec. Trans. Numer. Anal., 12 (2001), pp. 216–233. <http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.417.5302>`_
