Comment Analysis

# Classification

## Dataset

### 사용한 데이터셋
- **크롤링**
  <p>
  Selenium을 이용해 각 맛 별로 관련된 키워드를 통해 시음기 데이터 수집
        
  > ex) “sweet”은 ‘달달한’, ‘단맛’, ‘달콤’과 같은 키워드를 이용해 시음기 수집

  - **Bitter**: 814개의 시음기
  - **Sour**: 965개의 시음기
  - **Sweet**: 863개의 시음기
  </p><br/>

### 데이터셋 전처리
- **형태소 분석**
  <p>
  각 시음기를 KoNLPy의 Komoran 라이브러리를 이용하여 형태소 분석
  </p>

- **feature set 생성**
    <p>

    1. 특정 품사의 형태소만 사용
        
        맛을 나타내는 형태소만을 사용하기 위해 품사가 일반 부사, 어근, 일반 관형사인 형태소만을 사용
        
    2. 빈도수 순으로 feature set 생성
        
        전체 문서에서 출현 빈도가 높은 형태소를 feature set으로 이용
        
    
    ⇒ 568개의 맛을 나타내는 형태소를 feature set으로 사용
    </p>

- **TF-IDF**
    <p>
    TF-IDF는 단어마다 중요도를 고려하여 가중치를 주는 통계적인 표현 방법으로 단어의 중요도를 고려하기 때문에 문서에서 유의미한 정보를 얻어내는 데 효과적이다.

    - process
        1. 앞서 구한 feature set을 가지고 IDF table 생성
        2. 각 문서에서 feature set을 가지고 TF 계산<br/><br/>

    - 직접 구현
        <aside>
          1. <code>def freq_top_1000(file_dirs)</code>
              
        - description: 전체 문서에서 형태소 단위로 출현 빈도수가 높은 순으로 feature set 구성
        - parameter
            - file_dirs: [list] 전체 문서의 파일 경로
        - return
            - [list] 생성한 feature set

        </aside><br/>

        <aside>
          2. <code>def calculate_TF(file_dir, feature_set)</code>
              
        - description: 각 문서에서 TF 계산
        - parameter
            - file_dir: [string] TF를 계산할 문서의 경로
            - feature_set: [list] freq_top_1000으로 생성한 feature set
        - return
            - [list] 각 문서에서의 TF

        </aside><br/>

        <aside>
          3. <code>def calculate_IDF(file_dirs, feature_set)(file_dir, feature_set)</code>
              
        - description: 전체 문서에서의 IDF
        - parameter
            - file_dirs: [list] 전체 문서의 파일 경로
            - feature_set: [list] freq_top_1000으로 생성한 feature set
        - return
            - [list] 전체 문서에서의 IDF

        </aside><br/>

        <aside>
          4. <code>def TFIDF_norm(feature_set, TF, IDF)</code>
              
        - description: TF-IDF 정규화
        - parameter
            - feature_set: [lit] freq_top_1000으로 생성한 feature set
            - TF: [list] 각 문서에서의 TF 값
            - IDF: [list] 전체 문서에서의 IDF
        - return
            - [list] 정규화한 TF-IDF 값

        </aside><br/>

    </p>


## Classifier

### 사용한 모델
- **SVM classifier**
  <p>
  Decision Tree Classifier, KNN, Navie Bayes와 비교해봤을 때 SVM을 사용하는 것이 accuracy 0.74로 가장 높은 정확도를 보였다.<br/><br/>
  
  <img width="407" alt="accuracy1" src="https://github.com/PicShare-GCU/PicShare/assets/88196972/3889dc35-7c3b-4750-8a40-78ef55e41853">

  <img width="418" alt="accuracy2" src="https://github.com/PicShare-GCU/PicShare/assets/88196972/6c1fcd07-497d-41ef-9014-80c399e989c8">


  - SVM은 다양한 데이터 분포에서도 잘 작동하는 분류기법으로 정확도 측면에서 다른 분류기법들보다 우수한 결과를 가져온다.
  - bitter로는 잘 분류되지만, sour와 sweet 분류의 정확도는 높지 않다. 이는 ‘새콤달콤’ 처럼 두 맛을 모두 포함하는 단어 때문으로 추후에 개선해야 하는 문제이다.

  </p><br/><br/>


# Classification Model 앱에 적용

ONNX를 사용하여 안드로이드 앱에 scikit learn 모델을 배포하였다. ONNX는 머신러닝 모델을 한 프레임워크에서 다른 프레임워크로 변환하는데 사용된다.

  - Sklonnx 설치
    <p>안드로이드, 파이참 모두에서</p>

  - Kkha-2.1jar를 안드로이드에 설치 <br/>
    [https://ebbnflow.tistory.com/175](https://ebbnflow.tistory.com/175)

  - KOMORAN 설치
      1. settings.gradle<br/>

     ```groovy
     dependencyResolutionManagement {
         repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
         repositories {
             google()
             mavenCentral()
             maven {url 'https://jitpack.io'}
         }
    }
    ```

      2. build.gradle (Module)<br/>

     ```groovy
     implementation 'com.github.shin285:KOMORAN:3.3.4'
    ```
<br/><br/>

# Appendix

### 폴더 description