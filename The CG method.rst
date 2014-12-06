Syntax
=====

.. sourcecode:: c

    int bksp_dcg(dspmat *A, double *b, double tol, int max_iter, double *x);

Description
=====
線形方程式Ax=bをCG法を用いて解きます．
この解法は対称の疎行列向けのものとなっています．

現在はdoubleにのみ対応しており，前処理には未対応です．

Input Parameters
=====

* dspmat *A
 係数行列
* double *b
 右辺ベクトルの配列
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
* n = -4
 対称行列以外の疎行列を渡したことを表します．

References
=====