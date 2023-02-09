bias5 上で実行する。新たなディレクトリを作って、入力ファイルをコピー

    % cd
    % mkdir qsub_test
    % cd qsub_test
    % cp ~/gitc/data/5_NGS/ecoli.fastq .
    % cp ~/gitc/data/5_NGS/ecoli_genome.fa .

qsub用スクリプトを作成

    [user@bias5-login ~] emacs exec_bowtie2.sh

exec_bowtie2.sh の内容

    #!/bin/sh
    #PBS -l ncpus=8
    cd ${PBS_O_WORKDIR}
    bowtie2-build ecoli_genome.fa ecoli
    bowtie2 -p ${NCPUS} -U ecoli.fastq -x ecoli -S ecoli.sam

`${PBS_O_WORKDIR}` にはqsubを実行しているカレントディレクトリ名、`${NCPUS}`には２行目で設定した本ジョブで使用するCPU数(8)が入る。

qsub で実行

    [user@bias5-login ~] qsub exec_bowtie2.sh

実行状況の確認。何も出力されなければ終了している。

    [user@bias5-login ~] qstat -u user

ログアウトしてリモート端末に戻る

    [user@bias5-login ~] exit

ファイルコピー （bias5からローカル端末のカレントディレクトリ上へ）

    % scp user@bias5.nibb.ac.jp:ecoli.sam .


生物情報解析システムWikiページ (https://biaswiki.nibb.ac.jp/menu/)