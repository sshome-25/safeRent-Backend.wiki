```
<?xml version="1.0"?>
<!DOCTYPE module PUBLIC
          "-//Checkstyle//DTD Checkstyle Configuration 1.3//EN"
          "https://checkstyle.org/dtds/configuration_1_3.dtd">

<module name="Checker">
    <property name="charset" value="UTF-8"/>
    <property name="severity" value="warning"/>
    <property name="fileExtensions" value="java, properties, xml"/>
    
    <!-- 모듈 정보 파일 제외 -->
    <module name="BeforeExecutionExclusionFileFilter">
        <property name="fileNamePattern" value="module\-info\.java$"/>
    </module>
    
    <!-- 탭 문자 사용 금지 -->
    <module name="FileTabCharacter">
        <property name="eachLine" value="true"/>
    </module>
    
    <!-- 라인 길이 제한 -->
    <module name="LineLength">
        <property name="fileExtensions" value="java"/>
        <property name="max" value="100"/>
        <property name="ignorePattern" value="^package.*|^import.*|href\s*=\s*&quot;[^&quot;]*&quot;|http://|https://|ftp://"/>
    </module>
    
    <module name="TreeWalker">
        <!-- 기본 코드 스타일 검사 -->
        <module name="AvoidStarImport"/>
        <module name="NeedBraces"/>
        <module name="LeftCurly"/>
        <module name="RightCurly"/>
        <module name="OneStatementPerLine"/>
        
        <!-- 명명 규칙 -->
        <module name="PackageName">
            <property name="format" value="^[a-z]+(\.[a-z][a-z0-9]*)*$"/>
        </module>
        <module name="TypeName"/>
        <module name="MemberName">
            <property name="format" value="^[a-z][a-zA-Z0-9]*$"/>
        </module>
        <module name="ParameterName">
            <property name="format" value="^[a-z][a-zA-Z0-9]*$"/>
        </module>
        <module name="LocalVariableName">
            <property name="format" value="^[a-z][a-zA-Z0-9]*$"/>
        </module>
        
        <!-- 코드 형식 규칙 -->
        <module name="WhitespaceAround">
            <property name="allowEmptyConstructors" value="true"/>
            <property name="allowEmptyMethods" value="true"/>
            <property name="allowEmptyTypes" value="true"/>
            <property name="allowEmptyLoops" value="true"/>
            <property name="tokens" value="ASSIGN, BAND, BAND_ASSIGN, BOR, BOR_ASSIGN, BSR, BSR_ASSIGN, BXOR, 
                    BXOR_ASSIGN, COLON, DIV, DIV_ASSIGN, DO_WHILE, EQUAL, GE, GT, LAMBDA, LAND, 
                    LCURLY, LE, LITERAL_CATCH, LITERAL_DO, LITERAL_ELSE, LITERAL_FINALLY, 
                    LITERAL_FOR, LITERAL_IF, LITERAL_RETURN, LITERAL_SWITCH, LITERAL_SYNCHRONIZED, 
                    LITERAL_TRY, LITERAL_WHILE, LOR, LT, MINUS, MINUS_ASSIGN, MOD, MOD_ASSIGN, 
                    NOT_EQUAL, PLUS, PLUS_ASSIGN, QUESTION, RCURLY, SL, SLIST, SL_ASSIGN, SR, 
                    SR_ASSIGN, STAR, STAR_ASSIGN, LITERAL_ASSERT"/>
        </module>
        <module name="WhitespaceAfter"/>
        <module name="EmptyBlock">
            <property name="option" value="TEXT"/>
        </module>
        <module name="EmptyLineSeparator">
            <property name="allowNoEmptyLineBetweenFields" value="true"/>
        </module>
        <module name="MultipleVariableDeclarations"/>
        <module name="ArrayTypeStyle"/>
        
        <!-- 코드 품질 규칙 -->
        <module name="MissingSwitchDefault"/>
        <module name="FallThrough"/>
        <module name="UpperEll"/>
        <module name="ModifierOrder"/>
        <module name="EmptyCatchBlock">
            <property name="exceptionVariableName" value="expected"/>
        </module>
        
        <!-- Import 관련 규칙 -->
        <module name="RedundantImport"/>
        <module name="UnusedImports"/>
        <module name="IllegalImport"/>
        
        <!-- Google 스타일 가이드에서 추가적인 중요 규칙 -->
        
        <!-- 클래스 및 인터페이스 설계 -->
        <module name="OneTopLevelClass"/> <!-- 파일당 하나의 최상위 클래스만 허용 -->
        <module name="InterfaceTypeParameterName"/> <!-- 인터페이스 타입 파라미터 이름 규칙 -->
        <module name="NoFinalizer"/> <!-- finalizer 메서드 사용 금지 -->
        
        <!-- 포맷팅 -->
        <module name="GenericWhitespace"/> <!-- 제네릭 관련 공백 규칙 -->
        <module name="Indentation"> <!-- 들여쓰기 규칙 -->
            <property name="basicOffset" value="2"/>
            <property name="braceAdjustment" value="0"/>
            <property name="caseIndent" value="2"/>
            <property name="throwsIndent" value="4"/>
            <property name="lineWrappingIndentation" value="4"/>
            <property name="arrayInitIndent" value="2"/>
        </module>
        <module name="NoLineWrap"/> <!-- 패키지, import 문의 줄바꿈 금지 -->
        <module name="OperatorWrap"> <!-- 연산자 줄바꿈 규칙 -->
            <property name="option" value="NL"/>
            <property name="tokens" value="BAND, BOR, BSR, BXOR, DIV, EQUAL, GE, GT, LAND, LE, LITERAL_INSTANCEOF, LOR, 
                    LT, MINUS, MOD, NOT_EQUAL, PLUS, QUESTION, SL, SR, STAR"/>
        </module>
        
        <!-- 자바독(Javadoc) -->
        <module name="NonEmptyAtclauseDescription"/> <!-- Javadoc @절이 비어있지 않아야 함 -->
        
        <!-- 블록 관련 -->
        <module name="AvoidNestedBlocks"/> <!-- 중첩 블록 회피 -->
        
        <!-- 코딩 -->
        <module name="EqualsHashCode"/> <!-- equals와 hashCode 함께 정의 -->
        <module name="SimplifyBooleanExpression"/> <!-- 불필요하게 복잡한 boolean 표현식 간소화 -->
        <module name="SimplifyBooleanReturn"/> <!-- boolean 반환 간소화 -->
        
        <!-- 기타 중요 검사 -->
        <module name="OuterTypeFilename"/> <!-- 파일 이름과 클래스 이름 일치 확인 -->
        <module name="IllegalTokenText"> <!-- 특정 문자열 리터럴 제한 -->
            <property name="tokens" value="STRING_LITERAL, CHAR_LITERAL"/>
            <property name="format" value="\\u00(09|0(a|A)|0(c|C)|0(d|D)|22|27|5(C|c))|\\(0(10|11|12|14|15|42|47)|134)"/>
            <property name="message" value="특수 이스케이프 시퀀스 대신 유니코드 값이나 8진수 값을 사용하세요."/>
        </module>
        <module name="AvoidEscapedUnicodeCharacters"> <!-- 유니코드 이스케이프 제한 -->
            <property name="allowEscapesForControlCharacters" value="true"/>
            <property name="allowByTailComment" value="true"/>
            <property name="allowNonPrintableEscapes" value="true"/>
        </module>
        
        <!-- 약어 제한 -->
        <module name="AbbreviationAsWordInName">
            <property name="ignoreFinal" value="false"/>
            <property name="allowedAbbreviationLength" value="1"/>
        </module>
        
        <!-- case 구문 공백 제한 -->
        <module name="NoWhitespaceBeforeCaseDefaultColon"/>
        
        <!-- 변수 선언과 사용 거리 제한 -->
        <module name="VariableDeclarationUsageDistance"/>
        
        <!-- import 순서 -->
        <module name="CustomImportOrder">
            <property name="sortImportsInGroupAlphabetically" value="true"/>
            <property name="separateLineBetweenGroups" value="true"/>
            <property name="customImportOrderRules" value="STATIC###THIRD_PARTY_PACKAGE"/>
        </module>
        
        <!-- 메서드 파라미터 패딩 -->
        <module name="MethodParamPad"/>
        
        <!-- 특정 문자 앞에 공백 제한 -->
        <module name="NoWhitespaceBefore">
            <property name="tokens" value="COMMA, SEMI, POST_INC, POST_DEC, DOT"/>
            <property name="allowLineBreaks" value="true"/>
        </module>
        
        <!-- 괄호 패딩 -->
        <module name="ParenPad"/>
        
        <!-- 구분자 줄바꿈 -->
        <module name="SeparatorWrap">
            <property name="tokens" value="DOT"/>
            <property name="option" value="nl"/>
        </module>
        <module name="SeparatorWrap">
            <property name="tokens" value="COMMA"/>
            <property name="option" value="EOL"/>
        </module>
        
        <!-- 애노테이션 위치 -->
        <module name="AnnotationLocation">
            <property name="tokens" value="CLASS_DEF, INTERFACE_DEF, ENUM_DEF, METHOD_DEF, CTOR_DEF"/>
        </module>
        
        <!-- 주석 들여쓰기 -->
        <module name="CommentsIndentation"/>
    </module>
</module>
```

Google 스타일 가이드 Checkstyle 규칙 정리
기본 포맷팅 (Basic Formatting)

들여쓰기 (Indentation)

기본 들여쓰기: 2칸
연속 줄: 4칸 들여쓰기
배열 초기화: 2칸 들여쓰기
switch 문: case는 2칸 들여쓰기


중괄호 (Braces)

필수 사용: if, else, for, while 등 모든 제어문
왼쪽 중괄호 위치: 같은 줄에 배치 (K&R 스타일)
오른쪽 중괄호 위치: 코드 블록과 같은 들여쓰기 레벨


공백 (Whitespace)

연산자 주위: 공백 필요
키워드와 괄호 사이: 공백 필요
메서드 이름과 괄호 사이: 공백 없음
괄호 안: 공백 없음
컴마, 세미콜론 뒤: 공백 필요
콜론 주위: 공백 필요


줄 바꿈 (Line Wrapping)

최대 줄 길이: 100자
연산자 줄 바꿈: 연산자 앞에서 줄 바꿈
패키지, import 문: 줄 바꿈 금지



명명 규칙 (Naming Conventions)

패키지 이름 (Package Names)

모두 소문자, 숫자 허용
언더스코어 사용 금지
형식: ^[a-z]+(\.[a-z][a-z0-9]*)*$


클래스 이름 (Type Names)

UpperCamelCase 사용
명사 또는 명사구
약어는 모두 대문자 또는 첫 글자만 대문자


메서드 이름 (Method Names)

lowerCamelCase 사용
동사 또는 동사구


상수 이름 (Constant Names)

UPPER_SNAKE_CASE 사용
모두 대문자, 단어 사이에 언더스코어


변수 이름 (Variable Names)

멤버 변수: lowerCamelCase 사용
지역 변수: lowerCamelCase 사용
파라미터: lowerCamelCase 사용
한 글자 이름 지양 (for 루프의 i, j 등은 예외)


타입 매개변수 이름 (Type Parameter Names)

단일 대문자 또는 T로 끝나는 대문자
형식: (^[A-Z][0-9]?)$|([A-Z][a-zA-Z0-9]*[T]$)



프로그래밍 관행 (Programming Practices)

임포트 (Imports)

와일드카드 임포트 금지 (import java.util.*)
중복/사용하지 않는 임포트 금지
순서: 정적 임포트 → 제3자 패키지 임포트
알파벳 순으로 정렬


변수 선언 (Variable Declarations)

한 줄에 하나의 변수만 선언
사용 시점에 가깝게 선언


배열 (Arrays)

Java 스타일 선언: String[] args (C 스타일 String args[] 금지)


스위치 문 (Switch Statements)

항상 default 케이스 포함
Fall-through 사용 시 주석으로 명시


수정자 (Modifiers)

표준 순서 준수: public, protected, private, abstract, static, final, transient, volatile, synchronized, native


기타 코딩 규칙

equals와 hashCode 함께 정의
finalizer 메서드 사용 금지
boolean 표현식 간소화
중첩 블록 최소화



자바독 (Javadoc)

사용 위치

공개 클래스, 인터페이스, 메서드에 필수
간단한 getter/setter는 선택적


형식

태그 설명이 비어있지 않아야 함
첫 문장은 요약 문장으로 사용



기타 (Miscellaneous)

파일 관련

파일 이름과 최상위 클래스 이름 일치
한 파일에 하나의 최상위 클래스/인터페이스만 정의
탭 문자 사용 금지 (공백 사용)


특수 문자

유니코드 이스케이프는 필요한 경우만 사용
특수 이스케이프 시퀀스 대신 유니코드 값이나 8진수 값 사용 지양


약어 제한

클래스, 메서드 등의 이름에서 약어 사용 최소화
허용된 약어 길이: 1자