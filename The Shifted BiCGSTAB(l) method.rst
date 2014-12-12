Syntax
=====

.. sourcecode:: c

    int dshbicgstabl(dspmat *A, double *b, int l, double *sigma,
                              int sigma_size, double tol, int max_iter, double *x);

Description
=====
シフト線形方程式(A+σI)x=bをShifted BiCGSTAB(l)法を用いて解きます．
σは配列の形で複数個渡すことができます．
この解法は非対称の疎行列向けのものとなっています．

現在はdoubleにのみ対応しており，前処理には未対応です．

Input Parameters
=====

* dspmat *A
 係数行列
* double *b
 右辺ベクトルの配列
* int l
 パラメータ．lの値を大きくすると収束性が向上することが多いですが，計算量は増大していきます．
* double *sigma
 シフト量を格納する配列
* int sigma_size
 シフト量の個数
* double tol
 これを下回ったときに解法が収束したと見なす残差ノルム
* int max_iter
 最大反復回数
* double *x
 各方程式の初期近似解の配列．列ごとに初期近似解を格納します．順番は，各列についてシード方程式，sigma[0]，sigma[1]，…の順に格納する必要があります．シード方程式+シフト方程式の数だけの近似解を扱うので，その分のサイズを確保する必要があります．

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
`A. Frommer, BiCGSTAB(l) for Families of Shifted Linear Systems, (2003). <http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.15.5503>`_