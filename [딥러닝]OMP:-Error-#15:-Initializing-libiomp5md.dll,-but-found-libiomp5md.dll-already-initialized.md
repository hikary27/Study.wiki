딥러닝 모델중 CIFAR10을 사용하고 그 중 하나의 이미지 테스트 셋을 pyplot으로 시각화 할때 뜬 에러였다.
해당 코드만 돌리면 dead kernel이 뜨고 jupyter notebook이 자동으로 이를 재시작하는데 그래도 안됐다.
검색 결과 각종 라이브러리를 깔고 나서 이들끼리 충돌이 있어서 그렇다는 것을 알게 되었다.

해결 하기 위해서는 코드에 아래 코드를 추가해준다.

import os
os.environ['KMP_DUPLICATE_LIB_OK']='True'