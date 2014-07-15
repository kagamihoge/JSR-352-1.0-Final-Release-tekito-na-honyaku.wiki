XMLスキーマで定義されたジョブ定義言語（Job Specification Language:JSL）のディレクティブにより記述されたjobは、おおむねJob XMLとも呼称されます。

## 13.1 Validation Rules
バッチランタイムは、startメソッドが呼び出し元に処理を返す前に、JobOperatorのstart処理中にスキーマ・バリデーションを実行しなければなりません。スキーマ・バリデーションのエラーはJobStartExceptionになります。ランタイム実装はJSLの意味解析処理において二つの選択肢があります。

1. 呼び出し元に処理を返す前に、JobOperatorのstart処理中に意味解析を実行する。もし意味解析エラーが発生する場合、実装はJobStartExceptionをスローしなければならない。
1. job開始後に意味解析を実行する。もし意味解析エラーが発生する場合、実装はjobをFAILEDステータスで終了しなければならない。実装は問題解決のために十分なエラー情報をログ出力することが推奨される。

バッチランタイムが検出および処理すべき一般的な意味解析は以下に挙げますが、実査にはこの限りではありません。

1. 実行可能な要素が無い。
1. 遷移不能（例.next="value"の"value"が存在しない）。
1. 遷移先が循環している（例.step1:next=step2; step2:next=step1）。

## 13.2 JSL XSD

```xml
<?xml version='1.0' encoding='utf-8'?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"
    elementformdefault="qualified" targetnamespace="http://xmlns.jcp.org/xml/ns/javaee"
    xmlns:jsl="http://xmlns.jcp.org/xml/ns/javaee" version="1.0">
    <xs:annotation>
        <xs:documentation>
            Job Specification Language (JSL) specifies a job, its steps, and directs their
            execution. JSL also can be referred to as "Job XML".
        </xs:documentation>
    </xs:annotation>
    <xs:simpletype name="artifactRef">
        <xs:annotation>
            <xs:documentation>
                This is a helper type. Though it is not otherwise called out by this name
                in the specification, it captures the fact that the xs:string value refers 
                to a batch artifact, across numerous other JSL type definitions.
            </xs:documentation>
        </xs:annotation>
        <xs:restriction base="xs:string">
        </xs:restriction>
    </xs:simpletype>
    <xs:complextype name="Job">
        <xs:annotation>
            <xs:documentation>
                The type of a job definition, whether concrete or abstract. 
                This is the type of the root element of any JSL document.
            </xs:documentation>
        </xs:annotation>
        <xs:sequence>
            <xs:element name="properties" type="jsl:Properties" minoccurs="0" maxoccurs="1">
                <xs:annotation>
                    <xs:documentation>
                        The job-level properties, which are accessible via the 
                        JobContext.getProperties() API in a batch artifact.
                    </xs:documentation>
                </xs:annotation>
            </xs:element>
            <xs:element name="listeners" type="jsl:Listeners" minoccurs="0" maxoccurs="1">
                <xs:annotation>
                    <xs:documentation>
                        Note that "listeners" sequence order in XML does not imply order of 
                        execution by the batch runtime, per the specification.
                    </xs:documentation>
                </xs:annotation>
            </xs:element>
            <xs:choice minoccurs="0" maxoccurs="unbounded">
                <xs:element name="decision" type="jsl:Decision">
                </xs:element>
                <xs:element name="flow" type="jsl:Flow">
                </xs:element>
                <xs:element name="split" type="jsl:Split">
                </xs:element>
                <xs:element name="step" type="jsl:Step">
                </xs:element>
            </xs:choice>
        </xs:sequence>
        <xs:attribute name="version" use="required" type="xs:string" fixed="1.0">
        </xs:attribute>
        <xs:attribute name="id" use="required" type="xs:ID">
        </xs:attribute>
        <xs:attribute name="restartable" use="optional" type="xs:string">
        </xs:attribute>
    </xs:complextype>
    <xs:element name="job" type="jsl:Job">
        <xs:annotation>
            <xs:documentation>
                The definition of an job, whether concrete or abstract. 
                This is the type of the root element of any JSL document.
            </xs:documentation>
        </xs:annotation>
    </xs:element>
    <xs:complextype name="Listener">
        <xs:sequence>
            <xs:element name="properties" type="jsl:Properties" minoccurs="0" maxoccurs="1">
            </xs:element>
        </xs:sequence>
        <xs:attribute name="ref" use="required" type="jsl:artifactRef">
        </xs:attribute>
    </xs:complextype>
    <xs:complextype name="Split">
        <xs:sequence>
            <xs:element name="flow" type="jsl:Flow" minoccurs="0" maxoccurs="unbounded">
            </xs:element>
        </xs:sequence>
        <xs:attribute name="id" use="required" type="xs:ID">
        </xs:attribute>
        <xs:attribute name="next" use="optional" type="xs:string">
        </xs:attribute>
    </xs:complextype>
    <xs:complextype name="Flow">
        <xs:sequence>
            <xs:choice minoccurs="0" maxoccurs="unbounded">
                <xs:element name="decision" type="jsl:Decision">
                </xs:element>
                <xs:element name="flow" type="jsl:Flow">
                </xs:element>
                <xs:element name="split" type="jsl:Split">
                </xs:element>
                <xs:element name="step" type="jsl:Step">
                </xs:element>
            </xs:choice>
            <xs:group ref="jsl:TransitionElements" minoccurs="0" maxoccurs="unbounded">
            </xs:group>
        </xs:sequence>
        <xs:attribute name="id" use="required" type="xs:ID">
        </xs:attribute>
        <xs:attribute name="next" use="optional" type="xs:string">
        </xs:attribute>
    </xs:complextype>
    <xs:group name="TransitionElements">
        <xs:annotation>
            <xs:documentation>
                This grouping provides allows for the reuse of the 
                'end', 'fail', 'next', 'stop' element sequences which may appear at the end of a
                'step', 'flow', 'split' or 'decision'. The term 'TransitionElements' does not 
                formally appear in the spec, it is a schema convenience.
            </xs:documentation>
        </xs:annotation>
        <xs:choice>
            <xs:element name="end" type="jsl:End">
            </xs:element>
            <xs:element name="fail" type="jsl:Fail">
            </xs:element>
            <xs:element name="next" type="jsl:Next">
            </xs:element>
            <xs:element name="stop" type="jsl:Stop">
            </xs:element>
        </xs:choice>
    </xs:group>
    <xs:complextype name="Decision">
        <xs:sequence>
            <xs:element name="properties" type="jsl:Properties" minoccurs="0" maxoccurs="1">
                <xs:group ref="jsl:TransitionElements" minoccurs="0" maxoccurs="unbounded">
                </xs:group>
            </xs:element>
        </xs:sequence>
        <xs:attribute name="id" use="required" type="xs:ID">
        </xs:attribute>
        <xs:attribute name="ref" use="required" type="jsl:artifactRef">
        </xs:attribute>
    </xs:complextype>
    <xs:attributegroup name="TerminatingAttributes">
        <xs:attribute name="on" use="required" type="xs:string">
        </xs:attribute>
        <xs:attribute name="exit-status" use="optional" type="xs:string">
        </xs:attribute>
    </xs:attributegroup>
    <xs:complextype name="Fail">
        <xs:attributegroup ref="jsl:TerminatingAttributes">
        </xs:attributegroup>
    </xs:complextype>
    <xs:complextype name="End">
        <xs:attributegroup ref="jsl:TerminatingAttributes">
        </xs:attributegroup>
    </xs:complextype>
    <xs:complextype name="Stop">
        <xs:attributegroup ref="jsl:TerminatingAttributes">
            <xs:attribute name="restart" use="optional" type="xs:string">
            </xs:attribute>
        </xs:attributegroup>
    </xs:complextype>
    <xs:complextype name="Next">
        <xs:attribute name="on" use="required" type="xs:string">
        </xs:attribute>
        <xs:attribute name="to" use="required" type="xs:string">
        </xs:attribute>
    </xs:complextype>
    <xs:complextype name="CheckpointAlgorithm">
        <xs:sequence>
            <xs:element name="properties" type="jsl:Properties" minoccurs="0" maxoccurs="1">
            </xs:element>
        </xs:sequence>
        <xs:attribute name="ref" use="required" type="jsl:artifactRef">
        </xs:attribute>
    </xs:complextype>
    <xs:complextype name="ExceptionClassFilter">
        <xs:sequence>
            <xs:element name="include" minoccurs="0" maxoccurs="unbounded">
            </xs:element>
        </xs:sequence>
    </xs:complextype>
    <xs:complextype>
        <xs:sequence>
            <xs:attribute name="class" use="required" type="xs:string">
            </xs:attribute>
        </xs:sequence>
    </xs:complextype>
    <xs:element name="exclude" minoccurs="0" maxoccurs="unbounded">
        <xs:complextype>
            <xs:sequence>
                <xs:attribute name="class" use="required" type="xs:string">
                </xs:attribute>
            </xs:sequence>
        </xs:complextype>
    </xs:element>
    <xs:complextype name="Step">
        <xs:sequence>
            <xs:element name="properties" type="jsl:Properties" minoccurs="0" maxoccurs="1">
            </xs:element>
            <xs:element name="listeners" type="jsl:Listeners" minoccurs="0" maxoccurs="1">
                <xs:annotation>
                    <xs:documentation>
                        Note that "listeners" sequence order in XML does not imply order of 
                        execution by the batch runtime, per the specification.
                    </xs:documentation>
                </xs:annotation>
            </xs:element>
            <xs:choice minoccurs="0" maxoccurs="1">
                <xs:element name="batchlet" type="jsl:Batchlet">
                </xs:element>
                <xs:element name="chunk" type="jsl:Chunk">
                </xs:element>
            </xs:choice>
            <xs:element name="partition" type="jsl:Partition" minoccurs="0" maxoccurs="1">
                <xs:group ref="jsl:TransitionElements" minoccurs="0" maxoccurs="unbounded">
                </xs:group>
            </xs:element>
        </xs:sequence>
        <xs:attribute name="id" use="required" type="xs:ID">
        </xs:attribute>
        <xs:attribute name="start-limit" use="optional" type="xs:string">
        </xs:attribute>
        <xs:attribute name="allow-start-if-complete" use="optional" type="xs:string">
        </xs:attribute>
        <xs:attribute name="next" use="optional" type="xs:string">
        </xs:attribute>
    </xs:complextype>
    <xs:complextype name="Batchlet">
        <xs:sequence>
            <xs:element name="properties" type="jsl:Properties" minoccurs="0" maxoccurs="1">
            </xs:element>
        </xs:sequence>
        <xs:attribute name="ref" use="required" type="jsl:artifactRef">
        </xs:attribute>
    </xs:complextype>
    <xs:complextype name="Chunk">
        <xs:sequence>
            <xs:element name="reader" type="jsl:ItemReader">
            </xs:element>
            <xs:element name="processor" type="jsl:ItemProcessor" minoccurs="0" maxoccurs="1">
            </xs:element>
            <xs:element name="writer" type="jsl:ItemWriter">
            </xs:element>
            <xs:element name="checkpoint-algorithm" type="jsl:CheckpointAlgorithm" minoccurs="0" maxoccurs="1">
            </xs:element>
            <xs:element name="skippable-exception-classes" type="jsl:ExceptionClassFilter" minoccurs="0" maxoccurs="1">
            </xs:element>
            <xs:element name="retryable-exception-classes" type="jsl:ExceptionClassFilter" minoccurs="0" maxoccurs="1">
            </xs:element>
            <xs:element name="no-rollback-exception-classes" type="jsl:ExceptionClassFilter" minoccurs="0" maxoccurs="1">
            </xs:element>
        </xs:sequence>
        <xs:attribute name="checkpoint-policy" use="optional" type="xs:string">
            <xs:annotation>
                <xs:documentation>
                    Specifies the checkpoint policy that governs commit behavior for this chunk. 
                    Valid values are: "item" or "custom". The "item" policy means the chunk is 
                    checkpointed after a specified number of items are processed. 
                    The "custom" policy means the chunk is checkpointed according to a checkpoint 
                    algorithm implementation. Specifying "custom" requires that the 
                    checkpoint-algorithm element is also specified. It is an optional attribute. 
                    The default policy is "item". 
                    However, we chose not to define a schema-specified default for this attribute.
                </xs:documentation>
            </xs:annotation>
        </xs:attribute>
        <xs:attribute name="item-count" use="optional" type="xs:string">
            <xs:annotation>
                <xs:documentation>
                    Specifies the number of items to process per chunk when using the item 
                    checkpoint policy. It must be valid XML integer. 
                    It is an optional attribute. The default is 10. The item-count attribute is 
                    ignored for "custom" checkpoint policy. However, to make it easier for 
                    implementations to support JSL inheritance we abstain from defining a 
                    schema-specified default for this attribute.
                </xs:documentation>
            </xs:annotation>
        </xs:attribute>
        <xs:attribute name="time-limit" use="optional" type="xs:string">
            <xs:annotation>
                <xs:documentation>
                    Specifies the amount of time in seconds before taking a checkpoint for 
                    the item checkpoint policy. It must be valid XML integer. 
                    It is an optional attribute. The default is 0, which means no limit. 
                    However, to make it easier for implementations to support JSL inheritance 
                    we abstain from defining a schema-specified default for this attribute.
                    When a value greater than zero is specified, a checkpoint is taken 
                    when time-limit is reached or item-count items have been processed, 
                    whichever comes first. The time-limit attribute is ignored for 
                    "custom" checkpoint policy.
                </xs:documentation>
            </xs:annotation>
        </xs:attribute>
        <xs:attribute name="skip-limit" use="optional" type="xs:string">
            <xs:annotation>
                <xs:documentation>
                    Specifies the number of exceptions a step will skip if any configured 
                    skippable exceptions are thrown by chunk processing. It must be a valid 
                    XML integer value. It is an optional attribute. The default is no limit.
                </xs:documentation>
            </xs:annotation>
        </xs:attribute>
        <xs:attribute name="retry-limit" use="optional" type="xs:string">
            <xs:annotation>
                <xs:documentation>
                    Specifies the number of times a step will retry if any configured 
                    retryable exceptions are thrown by chunk processing. 
                    It must be a valid XML integer value. It is an optional attribute. 
                    The default is no limit.
                </xs:documentation>
            </xs:annotation>
        </xs:attribute>
    </xs:complextype>
    <xs:complextype name="ItemReader">
        <xs:sequence>
            <xs:element name="properties" type="jsl:Properties" minoccurs="0" maxoccurs="1">
            </xs:element>
        </xs:sequence>
        <xs:attribute name="ref" use="required" type="jsl:artifactRef">
        </xs:attribute>
    </xs:complextype>
    <xs:complextype name="ItemProcessor">
        <xs:sequence>
            <xs:element name="properties" type="jsl:Properties" minoccurs="0" maxoccurs="1">
            </xs:element>
        </xs:sequence>
        <xs:attribute name="ref" use="required" type="jsl:artifactRef">
        </xs:attribute>
    </xs:complextype>
    <xs:complextype name="ItemWriter">
        <xs:sequence>
            <xs:element name="properties" type="jsl:Properties" minoccurs="0" maxoccurs="1">
            </xs:element>
        </xs:sequence>
        <xs:attribute name="ref" use="required" type="jsl:artifactRef">
        </xs:attribute>
    </xs:complextype>
    <xs:complextype name="Property">
        <xs:attribute name="name" type="xs:string" use="required">
        </xs:attribute>
        <xs:attribute name="value" type="xs:string" use="required">
        </xs:attribute>
    </xs:complextype>
    <xs:complextype name="Properties">
        <xs:sequence>
            <xs:element name="property" type="jsl:Property" maxoccurs="unbounded" minoccurs="0">
            </xs:element>
        </xs:sequence>
        <xs:attribute name="partition" use="optional" type="xs:string">
        </xs:attribute>
    </xs:complextype>
    <xs:complextype name="Listeners">
        <xs:sequence>
            <xs:element name="listener" type="jsl:Listener" maxoccurs="unbounded" minoccurs="0">
            </xs:element>
        </xs:sequence>
    </xs:complextype>
    <xs:complextype name="Partition">
        <xs:sequence>
            <xs:choice minoccurs="0" maxoccurs="1">
                <xs:element name="mapper" type="jsl:PartitionMapper">
                </xs:element>
                <xs:element name="plan" type="jsl:PartitionPlan">
                </xs:element>
            </xs:choice>
            <xs:element name="collector" type="jsl:Collector" minoccurs="0" maxoccurs="1">
            </xs:element>
            <xs:element name="analyzer" type="jsl:Analyzer" minoccurs="0" maxoccurs="1">
            </xs:element>
            <xs:element name="reducer" type="jsl:PartitionReducer" minoccurs="0" maxoccurs="1">
            </xs:element>
        </xs:sequence>
    </xs:complextype>
    <xs:complextype name="PartitionPlan">
        <xs:sequence>
            <xs:element name="properties" type="jsl:Properties" minoccurs="0" maxoccurs="unbounded">
            </xs:element>
        </xs:sequence>
        <xs:attribute name="partitions" use="optional" type="xs:string">
        </xs:attribute>
        <xs:attribute name="threads" use="optional" type="xs:string">
        </xs:attribute>
    </xs:complextype>
    <xs:complextype name="PartitionMapper">
        <xs:sequence>
            <xs:element name="properties" type="jsl:Properties" minoccurs="0" maxoccurs="1">
            </xs:element>
        </xs:sequence>
        <xs:attribute name="ref" use="required" type="jsl:artifactRef">
        </xs:attribute>
    </xs:complextype>
    <xs:complextype name="Collector">
        <xs:sequence>
            <xs:element name="properties" type="jsl:Properties" minoccurs="0" maxoccurs="1">
            </xs:element>
        </xs:sequence>
        <xs:attribute name="ref" use="required" type="jsl:artifactRef">
        </xs:attribute>
    </xs:complextype>
    <xs:complextype name="Analyzer">
        <xs:sequence>
            <xs:element name="properties" type="jsl:Properties" minoccurs="0" maxoccurs="1">
            </xs:element>
        </xs:sequence>
        <xs:attribute name="ref" use="required" type="jsl:artifactRef">
        </xs:attribute>
    </xs:complextype>
    <xs:complextype name="PartitionReducer">
        <xs:sequence>
            <xs:element name="properties" type="jsl:Properties" minoccurs="0" maxoccurs="1">
            </xs:element>
        </xs:sequence>
        <xs:attribute name="ref" use="required" type="jsl:artifactRef">
        </xs:attribute>
    </xs:complextype>
</xs:schema>

```