About
=====

これは線形方程式Ax=b，
複数右辺ベクトルを持つ線形方程式AX=B，
シフト線形方程式(A+σI)x=b
を解くライブラリです．
Aは疎行列を対象としています．

現状，疎行列の読み込みはmatrix market形式のみ．
.mtxファイルを読み込む時点でCRS形式に変換．

密行列は列優先で格納する．
各解法は，近似解が収束した場合は収束までの反復回数，それ以外は負の数を返す．

複素数や前処理に対応したものをつくりたい．

Krylov subspace methods
=====

`CG法 <https://bitbucket.org/aldente39/bksp/wiki/The%20CG%20method>`_

`CR法 <https://bitbucket.org/aldente39/bksp/wiki/The%20CR%20method>`_

`BiCG法 <https://bitbucket.org/aldente39/bksp/wiki/The%20BiCG%20method>`_

`BiCGSTAB法 <https://bitbucket.org/aldente39/bksp/wiki/The%20BiCGSTAB%20method>`_

`BiCGSTAB(l)法 <https://bitbucket.org/aldente39/bksp/wiki/The%20BiCGSTAB(l)%20method>`_

`Block CG法 <The%20Block%20CG%20method>`_

`Block BiCGSTAB法 <https://bitbucket.org/aldente39/bksp/wiki/The%20Block%20BiCGSTAB%20method>`_

`Block BiCGSTAB(l)法 <https://bitbucket.org/aldente39/bksp/wiki/The%20Block%20BiCGSTAB(l)%20method>`_

`Shifted BiCG法 <https://bitbucket.org/aldente39/bksp/wiki/The%20Shifted%20BiCG%20method>`_

`Shifted BiCGSTAB(l)法 <https://bitbucket.org/aldente39/bksp/wiki/The%20Shifted%20BiCGSTAB(l)%20method>`_

Utility functions
=====