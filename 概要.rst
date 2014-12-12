About
=====
現状，疎行列の読み込みはmatrix market形式のみ．
.mtxファイルを読み込む時点でCRS形式に変換．

密行列は列優先で格納する．
各関数は，近似解が収束した場合は0，それ以外は負の数を返す．

そのうち複素数や前処理に対応したものをつくりたい．

Krylov subspace methods
=====

`CG法 <https://bitbucket.org/aldente39/bksp/wiki/The%20CG%20method>`_

`CR法 <https://bitbucket.org/aldente39/bksp/wiki/The%20CR%20method>`_

`BiCG法 <https://bitbucket.org/aldente39/bksp/wiki/The%20BiCG%20method>`_

`BiCGSTAB法 <https://bitbucket.org/aldente39/bksp/wiki/The%20BiCGSTAB%20method>`_

`BiCGSTAB(l)法 <https://bitbucket.org/aldente39/bksp/wiki/The%20BiCGSTAB(l)%20method>`_

`Block BiCGSTAB法 <https://bitbucket.org/aldente39/bksp/wiki/The%20Block%20BiCGSTAB%20method>`_

`Block BiCGSTAB(l)法 <https://bitbucket.org/aldente39/bksp/wiki/The%20Block%20BiCGSTAB(l)%20method>`_

`Shifted BiCG法 <https://bitbucket.org/aldente39/bksp/wiki/The%20Shifted%20BiCG%20method>`_

`Shifted BiCGSTAB(l)法 <https://bitbucket.org/aldente39/bksp/wiki/The%20Shifted%20BiCGSTAB(l)%20method>`_

Utility functions
=====