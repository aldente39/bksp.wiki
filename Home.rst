About
=====

これは線形方程式Ax=b，
複数右辺ベクトルを持つ線形方程式AX=B，
シフト線形方程式(A+σI)x=b
を解くライブラリです．
Aは疎行列を対象としています．

現状，疎行列の読み込みはmatrix market形式のみとなっております．
また，.mtxファイルを読み込んだ時点でCSR形式に変換します．

構造体dmatで表される密行列は列優先で値を格納します．
各解法は，近似解が収束した場合は収束までの反復回数，それ以外は負の数を返します．

尚，テストで使用している行列は
`The University of Florida Sparse Matrix Collection <http://www.cise.ufl.edu/research/sparse/matrices/>`_
から拝借しています．

TODO
=====
* 複素数への対応
* 前処理への対応
* 疎行列-ベクトル積，疎行列-密行列積をユーザ指定のコードへ置き換え可能にする（現在はmklのもののみ）
* MPIによるマルチノードでの動作

Example
=====

疎行列の読み込み，初期近似解，右辺の作成の後，Block CG法を用いて問題を解きます．
この例では，疎行列は
`bfwb398.mtx <http://www.cise.ufl.edu/research/sparse/matrices/Bai/bfwb398.html>`_
を使用しています．

.. sourcecode:: c

 #include <stdio.h>
 #include <bksp.h>

 int main(void) {

     int i, err;

     // read a matrix.
     dspmat *A = read_matrix_market("bfwb398.mtx");

     // the number of vectors.
     int s = 16;
     // tolerance.
     double tol = 1.0e-10;
     // limit of iteration count.
     int max_iter = 100;
     // create the initial approximation matrix.
     dmat *X = dmat_create(dspmat_rowsize(A), s);
     // create the right hand side matrix.
     dmat *B = dmat_create(dspmat_rowsize(A), s);
     for (i = 0; i < s; i++) {
         dmat_set(B, i, i, 1.0);
     }

     // execute the Block CG method.
     err = dblcg(A, B, tol, max_iter, X);

     // show results.
     if (err < 0) {
         printf("The Block CG method did not converged.\n");
         return -1;
     }
     printf("The Block CG method converged at iteration %d\n", err);

     return 0;
 }


Krylov Subspace methods
=====

* `CG法 <https://bitbucket.org/aldente39/bksp/wiki/The%20CG%20method>`_

* `CR法 <https://bitbucket.org/aldente39/bksp/wiki/The%20CR%20method>`_

* `BiCG法 <https://bitbucket.org/aldente39/bksp/wiki/The%20BiCG%20method>`_

* `BiCGSTAB法 <https://bitbucket.org/aldente39/bksp/wiki/The%20BiCGSTAB%20method>`_

* `BiCGSTAB(l)法 <https://bitbucket.org/aldente39/bksp/wiki/The%20BiCGSTAB(l)%20method>`_

* `Block CG法 <The%20Block%20CG%20method>`_

* `Block BiCGSTAB法 <https://bitbucket.org/aldente39/bksp/wiki/The%20Block%20BiCGSTAB%20method>`_

* `Block BiCGSTAB(l)法 <https://bitbucket.org/aldente39/bksp/wiki/The%20Block%20BiCGSTAB(l)%20method>`_

* `Shifted BiCG法 <https://bitbucket.org/aldente39/bksp/wiki/The%20Shifted%20BiCG%20method>`_

* `Shifted BiCGSTAB(l)法 <https://bitbucket.org/aldente39/bksp/wiki/The%20Shifted%20BiCGSTAB(l)%20method>`_

Utility functions
=====

* `dmat_create <Utility%20functions#rst-header-dmat-create>`_

* `dmat_get <Utility%20functions#rst-header-dmat-get>`_

* `dmat_set <Utility%20functions#rst-header-dmat-set>`_

* `dspmat_colsize <Utility%20functions#rst-header-dspmat-colsize>`_

* `dspmat_rowsize <Utility%20functions#rst-header-dspmat-rowsize>`_

* `read_matrix_market <Utility%20functions#rst-header-read-matrix-market>`_
