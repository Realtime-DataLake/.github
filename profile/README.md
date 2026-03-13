실시간 데이터 레이크 및 파이프라인 구축 with AWS
프로젝트 개요
실시간 데이터 처리 및 활용 능력은 기업의 비즈니스적 가치를 올리는 데 매우 중요합니다. 본 프로젝트는 이러한 요구에 맞추어 AWS 클라우드 환경에서 Kafka와 Spark Streaming을 활용하여 종단 간(End-to-End) 실시간 데이터 레이크 및 파이프라인을 구축하는 것을 목표로 합니다.
+1

본 파이프라인은 서울시 공공 자전거(따릉이) 데이터를 실시간으로 수집하고 처리합니다. 공공데이터 포털에서 제공하는 특정 시점의 대여소별 실시간 자전거 잔여 대수(상태 데이터)를 실시간으로 수집 및 비교 가공하여, 대여와 반납이라는 이벤트 데이터로 재창출합니다.

진행 기간: 2025.09 ~ 개발 중


개발자: 김휘래 

주요 기능

실시간 데이터 처리: 15초 간격으로 서울시 열린데이터광장 API를 호출하여 약 270여 개 정류소의 데이터를 수집 및 저장합니다. 잔여 대수가 감소하면 대여로, 증가하면 반납으로 카운트하여 실시간으로 처리합니다.


평균 기반 수요 예측: 축적된 데이터를 기반으로 요일과 시간대별 자전거 잔여 거치량의 통계적 평균을 계산합니다. 이를 통해 미래 특정 시각, 특정 지역의 자전거 예상 보유량을 사용자에게 제공합니다.
+1

데이터 파이프라인 아키텍처

데이터 수집: 서울시 공공데이터 API를 호출하여 원본 데이터를 획득합니다.


메시지 큐 전송: Kafka Producer를 구성하여 수집된 데이터를 Kafka Topic으로 전송합니다.


실시간 처리: Spark Streaming Job을 정의하여 Kafka에 적재된 데이터를 실시간으로 가져와 대여/반납 건수를 계산합니다.


데이터 레이크 적재: 연산이 완료된 대여/반납 건수 및 잔여 대수 데이터를 AWS S3에 저장합니다.


배치 처리 (통계): S3에 저장된 데이터를 기반으로 통계적 평균치를 계산하는 Spark Batch Job을 주기적으로 실행합니다.


데이터 질의: AWS Glue와 Athena 서비스를 활용하여 S3에 저장된 객체 데이터를 관계형 테이블 형식으로 조회합니다.


시각화: Python Dashboard(Plotly)가 Athena를 통해 S3 데이터를 쿼리하고, 그 결과를 시각화하여 대시보드 형태로 제공합니다.
+1

인프라스트럭처 및 배포 환경

클러스터 구성: 3대의 Kafka 서버(kafka-broker01~03)와 3대의 Spark 서버(spark01~03)를 Private Subnet에 배치하였습니다.


고가용성 확보: 각 서버를 서로 다른 가용 영역(ap-northeast-2b, 2c, 2d)에 분산 배치(Multi-AZ)하여, 특정 데이터 센터 장애 시에도 서비스가 중단되지 않도록 구성하였습니다.


네트워크 최적화: 비용 효율성을 고려하여 NAT Gateway를 사용하는 대신, NAT 인스턴스용 EC2를 Public Subnet에 배치하여 Private Subnet의 아웃바운드 통신을 처리합니다.


자동화 배포 (CI/CD): GitHub Actions와 AWS CodeDeploy를 사용하여 EC2 인스턴스까지의 코드 배포 파이프라인을 자동화하였습니다.


인프라 프로비저닝: 복잡한 클러스터 구성 및 환경 설정을 코드로 관리하기 위해 Ansible을 사용하였습니다.

주요 기술 스택
Data Ingestion & Queue: Apache Kafka, Confluent Python Kafka Client


Data Processing: Apache Spark Streaming, Spark Batch (on YARN 환경 구축) 

Data Lake & Query: AWS S3, AWS Glue, AWS Athena

Hadoop Ecosystem: YARN (리소스 관리), HDFS

Cluster Coordination: Apache ZooKeeper


Metadata Management: MySQL (Hive Metastore로 활용하여 Derby의 메타데이터 관리 한계 및 동시성 부재 문제 해결) 

CI/CD & Automation: GitHub Actions, AWS CodeDeploy, Ansible

관련 리포지토리

Pyspark Apps: https://github.com/riagnifo1004/pyspark-apps 


Kafka Producer: https://github.com/rlagnifo1004/kafka-producer 


Ansible Playbooks: https://github.com/rlagnifo1004/datalake-ansible-ploybook 

이 초안을 바탕으로 트러블슈팅 과정(예: Checkpointing 전략, Spark Job 재시작 시 데이터 처리 연속성 확보 등)을 README 하단에 별도 세션으로 추가해 드릴까요?
