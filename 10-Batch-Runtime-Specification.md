## 10.1 Batch Properties Reserved Namespace
バッチランタイムはjob、 step、 パーティーション、アーティファクトレベルのプロパティをサポートしています。プロパティ名のプレフィクスjavax.batchは、バッチランタイムとこの仕様および将来のバージョンに向けて、予約されています。アプリケーションと仕様実装はこのプレフィクスで始まる独自のプロパティ定義は禁止されています。アプリケーションは未定義の振る舞いによる危険を冒すことになります。

## 10.2 Job Metrics
バッチランタイムは以下のchunkタイプstepのメトリクスをサポートします。

1. readCount - 読み込みの成功回数。
1. writeCount - 書き込みの成功回数。
1. filterCount - ItemProcessorによってフィルターされた回数。
1. commitCount - トランザクションがコミットされた回数。
1. rollbackCount - トランザクションがロールバックされた回数。
1. readSkipCount - ItemReaderからスローされたスキップ可能例外の回数。
1. processSkipCount - ItemProcessorからスローされたスキップ可能例外の回数。
1. writeSkipCount - ItemWriterからスローされたスキップ可能例外の回数。

このメトリクスはStepExecutionランタイムオブジェクトを通して利用できます。StepExecutionの詳細な情報については10.9.10節を参照してください。

## 10.3 Job Runtime Identifiers
ジョブランタイムアーティファクトは以下の操作識別子でランタイムに一意定義されています。

| | |
|----|----|
|instanceId|ジョブインスタンスを表現するlong値。JobOperatorの"start"メソッドでjobが開始される度に新規のジョブインスタンスが作成されます。|
|executionId|次に実行を試行する特定のジョブインスタンスを表現するlong値。新規の実行は、最初にjobが開始されるときと、既存のjob実行がJobOperatorの"restart"メソッドでリスタートされる時に毎回、作成されます。注意点として、あるジョブインスタンスでは一度に一つのexecutionIdしかSTARTEDステータスは存在できません。|
|stepExecutionId|job実行内のある特定のstepを実行する試行をを表現するlong値。|

注意点として、instanceId, executionId, stepExecutionIdはジョブリポジトリ内ですべてグローバル・ユニークです。ジョブリポジトリの説明については7.4節を参照しだくさい。

## 10.4 JobOperator
JobOperatorインタフェースは、jobの開始・停止・リスタート・検査するための操作セットを提供します。このインタフェースの詳細な説明については10.9.6節を参照してください。JobOperatorインタフェースはファクトリーパターン経由で参照可能です。

```java
JobOperator jobOper = BatchRuntime.getJobOperator();
```

BatchRuntimeクラスの詳細については10.9.5節を参照してください。

## 10.5 Batch Artifact Loading
バッチアプリケーションを構成するすべてのバッチアーティファクトは以下の順序に従うローダーによってロードされます。

1. Implementation-specific loader  
バッチランタイムの実装は、Job XMLのバッチアーティファクト参照（例えば'ref='attribute）の実装クラス解決とインスタンス化の手段を、実装固有(implementation-specific)の方法で提供_する可能性があります_。バッチランタイムがバッチアーティファクト参照をインスタンス化しようとする時、実装固有のメカニズム（が一つでも存在すれば）が最初に試行されます。ローダーはインスタンスもしくはnullを返さなければなりません。  
実装固有ローダーの例はCDIやSpring DIになります。
1. Archive loader  
もし実装固有のメカニズムが存在しないかバッチアーティファクト参照の解決に失敗する（nullを返す）場合、バッチランタイムの実装はアーカイブローダーで参照を解決しなければなりません。ランタイムの実装は、参照名を実装クラス名にマッピングするbatch.xmlファイルを基にして、参照をルックアップで解決するアーカイブローダーを提供しなければなりません。ローダーはインスタンスもしくはnullを返さなければなりません。  
batch.xmlファイルは開発者がMETA-INFディレクトリ下のアプリケーション（WEB-INF/classes/META-INFの.warファイル）としてパッケージ化します。batch.xmlの詳細については10.7.1節を参照してください。  
1. Thread Context Class Loader  
もしアーカイブローダーがバッチアーティファクト参照の解決に失敗する（nullを返す）場合、バッチランタイム実装はクラス名で参照を解決してスレッドコンテキストクラスローダー(thread context class loader)を通してロードしなければなりません。ローダーはインスタンスかnullを返さなければなりません。

## 10.6 Job XML Loading
Job XMLはjobを開始するためのJobOperator.startコマンドの名前によって定義されます。

すべてのJob XML参照は以下の順序に従うローダーによってロードされます。

1. implementation-specific loader  
バッチランタイムの実装はJob XML参照をJob XMLドキュメントに解決する実装固有の手段を提供_しなければなりません_。  
実装固有ローダーの目的は、リポジトリ・ファイルシステム・リモートキャッシュなどの、アプリケーションアーカイブの外側からXMLロードを出来るようにするためです。  
1. archive loader  
もし実装固有メカニズムがJob XML参照の解決に失敗する場合、バッチランタイム実装はアーカイブローダーで参照を解決しなければなりません。実装はMETA-INF/batch-jobsディレクトリからルックアップして参照を解決するアーカイブローダーを提供しなければなりません。  
Job XMLドキュメントは開発者がMETA-INF/batch-jobsディレクトリ下にアプリケーション(WEB-INF/classes/META-INF/batch-jobsの.warファイル)と共にパッケージ化します。  
META-INF/batch-jobsの詳細については10.7.2節を参照してください。

## 10.7 Application Packaging Model
バッチアプリケーションを構成するバッチアーティファクトのパッケージングは一つではありません。標準的なjarファイルにパッケージ化したり、ターゲットの実行環境でサポートされている任意のJavaアーカイブタイプに含めることが可能です。たとえば、バッチアーティファクトはwarやEJB jarなどに含めることができ、バッチジョブを初期化するプログラム（例：JobOperatorのstartメソッドを用いるもの）のクラスローダースコープと同等な生存期間となります。

### 10.7.1 META-INF/batch.xml
バッチアプリケーションはバッチアーティファクトをロードするためにアーカイブローダー（10.5節を参照）を使用することがあります。アプリケーションはオプションのbatch.xmlによりダイレクトアーティファクトローディング(direct artifact loading)が可能です。batch.xmlはMETA-INFディレクトリ下に配置する必要があります。.jarファイルでは標準的なMETA-INFディレクトリで、.warファイルではWEB-INF/classes/META-INFディレクトリです。

batch.xmlのフォーマットとコンテンツは以下の通りです。

```xml
<batch-artifacts xmlns="http://xmlns.jcp.org/xml/ns/javaee">
    <ref id="<reference-name>" class="<impl-class-name>" />
</batch-artifacts>
```

入力：

| | |
|----|----|
|```<reference-name>```|バッチアーティファクトの参照名を指定する。Jo XMLのref= attributeで指定される値。|
|```<impl-class-name>```|バッチアーティファクト実装の完全修飾クラス名を指定する。|

注意点：

1. もし実装固有ローダーが使用される場合（10.5節参照）、実装固有ローダーがロードしたアーティファクトはbatch.xmlで指定されるアーティファクトより優先されます。
1. batch.xmlを使用するバッチアーティファクトのロードはJavaのデフォルトコンストラクタに依存します。

### 10.7.2 META-INF/batch-jobs
バッチアプリケーションはJob XMLドキュメントをロードするためにアーカイブローダー(10.6節を参照)を使用することがあります。META-INF/batch-jobsディレクトリ下にJob XMLドキュメントを配置することでアプリケーションはこのロード方法を実行します。.jarファイルではbatch-jobsディレクトリは標準META-INFディレクトリ下になり、.warファイルではWEB-INF/classes/META-INFディレクトリ下になります。注意点として、Job XMLドキュメントはbatch-jobsディレクトリでのみ有効で、サブディレクトリは無視されます。

META-INF/batch-jobsに配置されたたJob XMLドキュメントは規約に沿って<name>.xmlにします。

入力：

| | |
|----|----|
|```<name>```|Job XML名を指定する。JobOperator.startコマンドで指定する値。|
|.xml|META-INF/batch-jobs下のJob XMLファイルに要求されるファイルタイプ。|

注意点として、もし実装固有ローダー（10.6節参照）がJob XMLドキュメントをロードする場合、そのJon XMLドキュメントはMETA-INF/batch-jobs下に配置されたドキュメントより優先されます。

## 10.8 Restart Processing
JobOperator restartメソッドはJobExecutionをリスタートするために使用されます。JobExecutionがリスタート可能な場合とは、

* そのバッチのバッチステータスがSTOPPEDかFAILEDである。
* 最新のJobExecutionである。

リスタート時には、jobは以下のように処理されます。

1. 置換(Substitutions)(*1)処理
1. リスタートポジションが決定される。リスタートポジションは以下のどちらかです。
    1. もし<stop>要素で直前の実行が終了している場合、<stop>要素で指定された実行要素となる。
    1. 8.2.5節Step Sequenceで説明されたように、最初のジョブ開始時と同様に最初の実行要素が決定される。
1. リスタートポジションからスタート時には、各実行要素は再実行すべきかどうかを決定するために再検査(re-examined)されます。
    1. もし実行要素がallow-restart-if-complete=falseを指定するCOMPLETEDなstepな場合、直前の実行からこのstepへの完了ステータスに基づいた次の実行要素へと遷移します。
    1. もし実行要素がallow-restart-if-complete=trueを指定するCOMPLETEDなstepな場合、そのstepを再実行(re-run)して次の実行要素へと遷移します。
    1. もし実行要素がSTOPPEDかFAILEDなstepな場合、stepをリスタートして次の実行要素に遷移します。  
    注意点として、もしパーティーションstepな場合、以前に完了しなかったパーティーションのみがリスタートされます。この振る舞いはPartitionPlanを通して上書きでき、PartitionPlanの詳細については10.9.4節に記述されています。
    1. もし実行要素がdecisionな場合、decisionを実行して次の実行要素に遷移します。
    1. もし実行要素がflowな場合、flowの最初の実行要素を調査(examine)して上記3.aに書いてある実行要素の調査を続けます。flowの全ての実行要素が調査され終わった時、flowで調査された最終実行要素の完了ステータスに基づいてフロ―の遷移(flow's transition)が行われます。
    1. もし実行要素がsplitの場合、splitの各flowをリスタートして上記3.aに書いてある実行要素の調査を続けます。splitの全flowが調査され終わった時、次の実行要素へとstplitの遷移(split's transition)が行われます。

 *1 8.8.1節あたりに書いてあるSubstitution Processingのことだと思われる。

### 10.8.1 Job Parameters on Restart
ジョブパラメーター値はある実行から次の実行へと引き継がれません。ジョブリスタート時のすべてのジョブパラメータの置換は、リスタート時に指定されるジョブパラメータのみに基づいて実行されます。

### 10.8.2 Job XML Substitution during Restart
jobのリスタートルールは8.8.1.8節を参照してください。

## 10.9 Supporting Classes

### 10.9.1 JobContext

```java
package javax.batch.runtime.context;

import java.util.Properties;

import javax.batch.runtime.BatchStatus;

/**
 * JobContextは現在のjob実行に関する情報を提供します。
 */
public interface JobContext {

    /**
     * job名の取得。
     * @return 'id'属性の値
     */
    public String getJobName();
    
    /**
     * getTransientUserDataメソッドは現在のJob XML実行要素に属する一時的(transient)なデータオブジェクトを返します。
     * @return ユーザ指定(user-specified)の型
     */
    public Object getTransientUserData();
    
    /**
     * setTransientUserDataメソッドは現在のバッチコンテキストに一時的なデータオブジェクトを設定します。
     * @param data ユーザ指定の型
     */
    public void setTransientUserData(Object data);
    
    /**
     * getInstanceIdメソッドは現在のジョブインスタンスIDを返します。
     * @return ジョブインスタンスID
     */
    public long getInstanceId();
    
    /**
     *getExecutionIdメソッドは現在のjob実行IDを返します。
     * @return job実行ID
     */
    public long getExecutionId();
    
    /**
     * getPropertiesメソッドはジョブ定義で指定されたジョブレベルプロパティを返します。
     * @return ジョブレベルプロパティ
     */
    public Properties getProperties();
    
    /**
     * getBatchStatusメソッドはバッチステータスからジョブコンテキストに設定されたバッチステータス値を返します。
     * @return バッチステータスの文字列
     */
    public BatchStatus getBatchStatus();
    
    /**
     * getExitStatusメソッドはsetExitStatusメソッドでジョブコンテキストに設定された完了ステータス値かnullを返します。
     * @return 完了ステータスの文字列
     */
    public String getExitStatus();
    
    /**
     * setExitStatusメソッドは現在のjobにユーザ指定の完了ステータスを設定します。
     * jobが終了するとき、jobの完了ステータスはsetExitStatusで設定された値になります。
     * もしsetExitStatusが呼ばれていないかnullが設定された場合、完了ステータスはデフォルトであるjobのバッチステータスになります。
     * @Param status ステータスの文字列
     */
    public void setExitStatus(String status);
    
}

```

### 10.9.2 StepContext

```java
package javax.batch.runtime.context;

import java.io.Serializable;
import java.util.Properties;

import javax.batch.runtime.BatchStatus;
import javax.batch.runtime.Metric;

/**
 * StepContextはjob実行における現在のstepに関する情報を提供します。
 */
public interface StepContext {
    /**
     * step名の取得。
     * @return <step>の'id'属性値
     */
    public String getStepName();

    /**
     * getTransientUserDataメソッドは現在のJob XML実行要素に属する一時的なデータオブジェクトを返します。
     * @return ユーザ指定(user-specified)の型
     */
    public Object getTransientUserData();

    /**
     * setTransientUserDataメソッドは現在のバッチコンテキストに一時的なデータオブジェクトを設定します。
     * @param data ユーザ指定の型
     */
    public void setTransientUserData(Object data);

    /**
     * getStepExecutionIdメソッドは現在のstep実行IDを返します。
     * @return step実行ID
     */
    public long getStepExecutionId();

    /**
     * getPropertiesメソッドはジョブ定義で指定されたステップレベルプロパティを返します。
     * @return ステップ(*1)レベルプロパティ
     */
    public Properties getProperties();

    /**
     * getPersistentUserDataメソッドは現在のstepに属する永続的な(persistent)データオブジェクトを返します。
     * ユーザデータ型はjava.util.Serializableの実装が必須です。
     * このデータはstepのチェックポイントの一部として保存されます。
     * チェックポイントが無いstepでは、step終了後に保存されます。
     * このデータはリスタート時に利用可能です。
     * @return ユーザ指定の型
     */
    public Serializable getPersistentUserData();


    /**
     * setPersistentUserDataメソッドは現在のstepに永続的なデータオブジェクトを設定します。
     * ユーザデータ型はjava.util.Serializableの実装が必須です。
     * このデータはstepのチェックポイントの一部として保存されます。
     * チェックポイントが無いstepでは、step終了後に保存されます。
     * このデータはリスタート時に利用可能です。
     * @param data ユーザ指定の型
     */
    public void setPersistentUserData(Serializable data);

    /**
     * getBatchStatusメソッドは現在のstepのバッチステータスを返します。
     * この値はバッチランタイムによって設定され、バッチステータスの何らかの変更により変化します。
     * @return バッチステータスの文字列
     */
    public BatchStatus getBatchStatus();

    /**
     * getExitStatusメソッドはsetExitStatusメソッドでステップコンテキストに設定された完了ステータス値かnullを返します。
     * @return 完了ステータスの文字列
     */
    public String getExitStatus();
    
    /**
     * setExitStatusメソッドは現在のstepにユーザ指定の完了ステータスを設定します。
     * stepが終了するとき、stepの完了ステータスはsetExitStatusで設定された値になります。
     * もしsetExitStatusが呼ばれていないかnullが設定された場合、完了ステータスはデフォルトであるstepのバッチステータスになります。
     * @Param status ステータスの文字列
     */
    public void setExitStatus(String status);

    /**
     * getExceptionメソッドはステップレベルバッチアーティファクトがバッチランタイムにスローした最後の例外を返します。
     * @return 最後の例外
     */
    public Exception getException();

    /*
     * getMetricsメソッドはステップレベルメトリクスの配列を返します。
     * これらのデータはコミットやスキップなどの計測値です。
     * @see javax.batch.runtime.metric.Metric 標準のメトリクス定義
     * @return metrics array
     */
    public Metric[] getMetrics();

}

```

 *1 原文はjobになってるけどタブンstepだと思う。

### 10.9.3 Metric

```java
package javax.batch.runtime;

/**
 * Metricインタフェースはバッチランタイムによって記録されるジョブメトリクスを定義します。
 */
public interface Metric {
    public enum MetricType {READ_COUNT, WRITE_COUNT, COMMIT_COUNT,
          ROLLBACK_COUNT, READ_SKIP_COUNT, PROCESS_SKIP_COUNT, FILTER_COUNT,
          WRITE_SKIPCOUNT}

    /**
     * getNameメソッドはメトリクスのタイプを返します。
     * @return メトリクスのタイプ
     */
    public MetricType getType();

    /**
     * getValueメソッドはメトリクスの値を返します。
     * @return メトリクスの値
     */
    public long getValue();
}

```

### 10.9.4 PartitionPlan

```java
package javax.batch.api.partition;

import java.util.Properties;

/**
 * PartitionPlanは @PartitionMapper メソッドによって設定されるパーティーション処理情報を運搬するためのヘルパークラスです。
 *
 * PartitionPlanには下記が含まれます。
 * <ol>
 * <li>パーティーションインスタンスの数</li>
 * <li>パーティーションを実行するスレッド数</li>
 * <li>各パーティーションごとの置換プロパティ</li>
 * </ol>
 */
public interface PartitionPlan {
    
    /**
     * パーティーション数の設定。
     * @param count パーティーション数の指定
     */
    public void setPartitions(int count);

    /**
     * 前回job実行時のパーティーション数をオーバーライドするかどうかを指定します。
     * stepのリスタート時にのみ適用され、デフォルトはfalseです。
     * <p>
     * falseが指定された場合、パーティーション数は前回実行時の値が使われ、
     * 新しいパーティーション数が現在の実行で設定されてもすべて無視されます。
     * 加えて、前回job実行のパーティーション結果は記憶されており、未完了パーティーションのみが再処理されます。
     * <p>
     * trueが指定された場合、パーティーション数は現在の実行の値が使われ、今までの
     * パーティーションの全結果は廃棄されます。
     * 任意のリソースについて、前回実行時における中途の状態を取り消すか
     * クリーンアップすることは、アプリケーションの責任です。
     * PartitionReducerアーティファクトのrollbackPartitionedStepメソッドは、
     * 任意のパーティーションがクリーンアップ・フックを提供するための処理を開始する前に、リスタート中に呼ばれます。
     */
    public void setPartitionsOverride(boolean override);

    /**
     * パーティーションの現在値が設定をオーバーライドしているかを返します。
     * @return 設定をオーバーライドしているかどう。あ
     */
    public boolean getPartitionsOverride();

    /**
     * スレッド数。
     * デフォルトはゼロで、スレッド数とパーティーション数が等しいことを意味します。
     * @param count スレッド数の指定
     */
    public void setThreads(int count);

    /**
     * パーティーションのセット用に置換プロパティオブジェクトの配列を設定する。
     * @param props プロパティオブジェクト配列を指定
     */
    public void setPartitionProperties(Properties[] props);

    /**
     * パーティーション数の取得。
     * @return パーティーション数
     */
    public int getPartitions();

    /**
     * スレッド数の取得。
     * @return スレッド数
     */
    public int getThreads();

    /**
     * Partition Propertiesオブジェクトの配列を取得する。
     * @return Partition Propertiesオブジェクトの配列
     */
    public Properties[] getPartitionProperties();
}

```

```java
package javax.batch.api.partition;

import java.util.Properties;

/**
 * PartitionPlanImplクラスはPartitionPlanのベーシックな実装を提供します。
 */
public class PartitionPlanImpl implements PartitionPlan {
    private int partitions= 0;
    private boolean override= false;
    private int threads= 0;
    Properties[] partitionProperties= null;

    @Override
    public void setPartitions(int count) {
        partitions= count;
        // デフォルトのスレッド数はパーティーション数となる。
        if (threads == 0) threads= count;
    }
    
    @Override
    public void setThreads(int count) {
        threads= count;
    }
    
    @Override
    public void setPartitionsOverride(boolean override) {
        this.override= override;
    }

    @Override
    public boolean getPartitionsOverride() {
        return override;
    }

    @Override
    public void setPartitionProperties(Properties[] props) {
        partitionProperties= props;
    }

    @Override
    public int getPartitions() {
        return partitions;
    }

    @Override
    public int getThreads() {
        return threads;
    }

    @Override
    public Properties[] getPartitionProperties() {
        return partitionProperties;
    }
}

```

### 10.9.5 BatchRuntime

```java
package javax.batch.runtime;

/**
 * BatchRuntimeはバッチランタイム環境を表現しています。
 */
import javax.batch.operations.JobOperator;

/**
 * BatchRuntimeはJSR 352のバッチランタイムを表現しています。
 * JobOperatorインタフェースへのファクトリーアクセスを提供します。
 */
public class BatchRuntime {

    /**
     * getJobOperatorファクトリーメソッドはJobOperatorインタフェースのインスタンスを返します。
     * @return JobOperatorインスタンス
     */
    public static JobOperator getJobOperator() {return null;}
}

```

### 10.9.6 BatchStatus

```java
package javax.batch.runtime;

/**
 * BatchStatus enumはjobの取り得るバッチステータスを定義します。
 */
public enum BatchStatus {STARTING, STARTED, STOPPING,
                  STOPPED, FAILED, COMPLETED, ABANDONED }

```

### 10.9.7 JobOperator

```java
package javax.batch.operations;

import java.util.List;
import java.util.Set;
import java.util.Properties;
import javax.batch.runtime.JobExecution;
import javax.batch.runtime.JobInstance;
import javax.batch.runtime.StepExecution;


/**
 * JobOperatorはバッチジョブ操作のインターフェースを提供します。
 * JobOperatorを通して、プログラムはjobの開始・終了・リスタートが可能です。 
 * 加えて、job履歴の検査、以前に実行したjobと現在実行中jobの探索が可能です。
 *
 * JobOperatorインタフェースにはセキュリティ制約がありません。
 * ただし、このインタフェースの実装者が独自のセキュリティスキーマでJobOperatorのメソッドを制限することは自由です。
 * このインタフェースの実装者はJobSecurityExceptionを使用してセキュリティスキーマに基づいて制限される任意のメソッドを終了させるべきです。
 */
public interface JobOperator {
    /**
     * バッチランタイムが把握するすべてのjob名のsetを返します。
     *
     * @return job名のset
     * @throws JobSecurityException
     */
    public Set<String> getJobNames() throws JobSecurityException;
    
    /**
     * 指定された名前でジョブインスタンスの個数を返します。
     *
     * @param jobName job名
     * @return 指定されたジョブ名のインスタンスの個数
     * @throws NoSuchJobException
     * @throws JobSecurityException
     */
     public int getJobInstanceCount(String jobName) throws
        NoSuchJobException,
        JobSecurityException;
    
    /**
     * 指定された名前でjobに属するすべてのジョブインスタンスを新しい順で返します。
     *
     * @param jobName job名
     * @param start ジョブインスタンス全件リストから取得するための相対開始位置（ゼロ開始）を指定
     * @param count ジョブインスタンス全件リストの開始位置から取得するジョブインスタンス数を指定
     * @return JobInstanceのリスト
     * @throws NoSuchJobException
     * @throws JobSecurityException
     */
     public List<JobInstance> getJobInstances(String jobName, int start,
       int count)throws NoSuchJobException, JobSecurityException;
    
    /**
     * 指定された名前で実行中のジョブインスタンスの実行idを返します。
     * @param jobName job名の指定
     * @return 実行idのリスト
     * @throws NoSuchJobException
     * @throws JobSecurityException
     */
    public List<Long> getRunningExecutions(String jobName) throws
       NoSuchJobException, JobSecurityException;
    
    /**
     * 指定されたジョブインスタンスのジョブパラメータを返します。
     * インスタンスが最初にstartメソッドで作成されたときに指定されたkey/valueペアです。
     * 
     * @param executionId パラメータを取得対象の実行ID
     * @return key/valueジョブパラメータのPropertiesオブジェクト
     * @throws NoSuchJobExecutionException
     * @throws JobSecurityException
     */
    public Properties getParameters(long executionId)
                throws NoSuchJobExecutionException, JobSecurityException;

    /**
     * 新規ジョブインスタンスの生成と最初の実行を開始をします。
     *
     * 注意点として、jobを定義するJob XMLは、バッチランタイム実装が規定する方法に
     * 従い、by nameで最初に検索されます。これは実装依存になるでしょう。
     * もしJob XMLがこの方法で見つからなかった場合、バッチランタイムは、現在の
     * クラスローダーでMETA-INF/batch-jobsディレクトリから、リソースとして指定された
     * Job XMLを検索します。
     * META-INF/batch-jobsディレクトリ下のJob XMLファイルはnaming conventionで
     * "name".xmlに従い、"name"はjobXMLNameパラメータの値(下記参照)になります。
     * 
     * @param jobXMLName jobが定義されているJob XMLの名前
     * @param jobParameters Job XMLの属性置換(attribute substitution)のためのkeywork/valueペア
     * @return job実行ID
     * @throws JobStartException
     * @throws JobSecurityException
     */
    public long start(String jobXMLName, Properties jobParameters) throws
      JobStartException, JobSecurityException;

    /**
     * failedかstoppedしたジョブインスタンスをリスタートします。
     *
     * @param executionId リスタートする実行を指定する。最新の実行でなければなりません。
     * @param restartParameters Job XMLの属性置換のためのkeywork/valueペア
     * @return 新しい実行ID
     * @throws JobExecutionAlreadyCompleteException
     * @throws NoSuchJobExecutionException
     * @throws JobExecutionNotMostRecentException,
     * @throws JobRestartException
     * @throws JobSecurityException
     */
    public long restart(long executionId, Properties restartParameters)
                throws JobExecutionAlreadyCompleteException,
    }

    /**
     * 実行中のjobを停止するリクエストをします。
     * このメソッドはjob実行停止の通知したあとreturnします。job実行の正常停止は
     * 非同期に行われます。
     * 注意点として、JobOperatorはjob停止を保証しません。行儀の悪いバッチアプリケーション
     * が制御を離さない可能性があるためです。
     * <p>
     * パーティーションbatchlet stepでは、アクティブでパーティーション処理中の
     * 各スレッドでBatchletのstopメソッドが呼びだれます。
     * 
     * @param executionId 停止するjobを指定。実行中のjob実行でなければならない。
     * @throws NoSuchJobExecutionException
     * @throws JobExecutionNotRunningException
     * @throws JobSecurityException
     */
    public void stop(long executionId) throws NoSuchJobExecutionException,
    JobExecutionNotRunningException, JobSecurityException;

    /**
     * バッチステータスをABANDONEDに設定します。インスタンスは一つも実行していない
     * 必要があります。
     * <p>
     * 注意点として、ABANDONEDな実行はリスタート不可能です。
     *
     * @param executionId abandonするjob実行
     * @throws NoSuchJobExecutionException
     * @throws JobExecutionIsRunningException
     * @throws JobSecurityException
     */
    public void abandon(long executionId) throws
    NoSuchJobExecutionException,
    JobExecutionIsRunningException, JobSecurityException;

    /**
     * 指定された実行IDのジョブインスタンスを返します。
     *
     * @param executionId job実行の指定
     * @return ジョブインスタンス
     * @throws NoSuchJobExecutionException
     * @throws JobSecurityException
     */
    public JobInstance getJobInstance(long executionId) throws
    NoSuchJobExecutionException, JobSecurityException;
    
    /**
     * 指定されたジョブイスタンスに属するすべてのjob実行を返します。
     *
     * @param jobInstance ジョブインスタンスの指定
     * @return job実行のリスト
     * @throws NoSuchJobInstanceException
     * @throws JobSecurityException
     */
    public List<JobExecution> getJobExecutions(JobInstance instance) throws
      NoSuchJobInstanceException, JobSecurityException;
    
    /**
     * 指定された実行IDのjob実行を返します。
     *
     * @param executionId job実行の指定
     * @return job実行
     * @throws NoSuchJobExecutionException
     * @throws JobSecurityException
     */
    public JobExecution getJobExecution(long executionId) throws
      NoSuchJobExecutionException, JobSecurityException;

    /**
     * 指定された実行IDのStepExecutionsを返します。
     *
     * @param executionId job実行の指定
     * @return step実行のリスト（順序保障無し）
     * @throws NoSuchJobExecutionException
     * @throws JobSecurityException
     */
    public List<StepExecution> getStepExecutions(long jobExecutionId)
    throws NoSuchJobExecutionException, JobSecurityException;

}

```

### 10.9.8 JobInstance

```java
package javax.batch.runtime;

public interface JobInstance {
    /**
     * このJobInstanceのユニークなIDを取得します。
     * @return インスタンスID
     */
    public long getInstanceId();
    
    /**
     * job名の取得。
     * @return <job>の'id'属性値
     */
    public String getJobName();
}

```

### 10.9.9 JobExecution

```java
package javax.batch.runtime;

import java.util.Date;
import java.util.Properties;

public interface JobExecution {
    /**
     * このJobExecutionのユニークなIDを取得します。
     * @return 実行ID
     */
    public long getExecutionId();
    /**
     * job名の取得。
     * @return <job>の'id'属性値
     */
    public String getJobName();
    /**
     * この実行のバッチステータスを取得します。
     * @return バッチステータス値
     */
    public BatchStatus getBatchStatus();
    /**
     * STARTEDステータスになった時間の取得。
     * @return date (time)
     */
    public Date getStartTime();
    /**
     * COMPLETED, STOPPED, FAILED終了ステータスになった時間の取得。
     * @return date (time)
     */
    public Date getEndTime();
    /**
     * 完了ステータスの取得。
     * @return 完了ステータス.
     */
    public String getExitStatus();
    /**
     * 実行が作成された時間の取得。
     * @return date (time)
     */
    public Date getCreateTime();
    /**
     * 実行が最後に更新された時間の取得。
     * @return date (time)
     */
    public Date getLastUpdatedTime();
    /**
     * この実行のジョブパラメータの取得。
     * @return ジョブパラメータ
     */
    public Properties getJobParameters();

}

```

### 10.9.10 StepExecution

```java
package javax.batch.runtime;

import java.util.Date;
import java.io.Serializable;

public interface StepExecution {
    /**
     * StepExecutionのユニークIDの取得。
     * @return StepExecution id
     */
    public long getStepExecutionId();
    /**
     * step名の取得。
     * @return <step>の'id'属性
     */
    public String getStepName();
    /**
     * step実行のバッチステータスの取得。
     * @return batch status.
     */
    public BatchStatus getBatchStatus();
    /**
     * このstepが開始された時間の取得。
     * @return date (time)
     */
    public Date getStartTime();
    /**
     * このstepが終了した時間の取得。
     * @return date (time)
     */
    public Date getEndTime();
    /**
     * stepの完了ステータスの取得。
     * @return exit status
     */
    public String getExitStatus();
    /**
     * ユーザ永続データの取得。
     * @return persistent data
     */
    public Serializable getUserPersistentData();
    /**
     * stepのメトリクスの取得。
     * @return array of metrics
     */
    public Metric[] getMetrics();
}

```

### 10.9.11 Batch Exception Classes
この仕様はjavax.batch.operationsパッケージでバッチ例外クラスを定義します。注意点として、すべてのバッチ例外はBatchRuntimeExceptionクラスをベースとしたサブクラスで、このベースクラスはjava.lang.RuntimeExceptionのサブクラスになります。以下のバッチ例外クラスが定義されます。

1. JobExecutionAlreadyCompleteException
1. JobExecutionIsRunningException
1. JobExecutionNotMostRecentException
1. JobExecutionNotRunningException
1. JobRestartException
1. JobSecurityException
1. JobStartException
1. NoSuchJobException
1. NoSuchJobExecutionException
1. NoSuchJobInstanceException