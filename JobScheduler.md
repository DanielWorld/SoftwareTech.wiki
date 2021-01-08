
JobScheduler 는 개발자가 백그라운드 task 를 정의하고 언제 이 작업이 실행될지 정할 수 있게 도와준다. 따라서 필요할 때만 깨어 작업을 시작하기 때문에 전력소비를 줄일 수 있다.

- Step 1 : https://codechacha.com/ko/android-jobscheduler-and-jobservice/
- Step 2 : jobFinisehd(params, true) 를 호출할 경우 rescheduling 을 진행하는데 이 때 interval time 등은 JobInfo.Builder.setBackoffCriteria(initTime, policy) rule 에 따른다.