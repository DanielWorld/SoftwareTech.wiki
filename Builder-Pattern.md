생성자 (constructor) 의 파라미터를 다양하게 조합해서 사용해야 할 때, <br>
생성자 (constructor) 가 쓸데없이 많아지는 코드를 방지하기 위해 사용하는 Design Pattern
<br/><br/>

코드 예시
```java
public class FrameworkSettings {

    private String clientId;
    private String clientSecret;
    private String firmwareVersion;
    private String extraInfo;
    private String modelId;

    FrameworkSettings(Builder builder) {
        this.clientId = builder.clientId;
        this.clientSecret = builder.clientSecret;
        this.firmwareVersion = builder.firmwareVersion;
        this.extraInfo = builder.extraInfo;
        this.modelId = builder.modelId;
    }

    public String getClientId() {
        return clientId;
    }

    public String getClientSecret() {
        return clientSecret;
    }

    public String getFirmwareVersion() {
        return firmwareVersion;
    }

    public String getExtraInfo() {
        return extraInfo;
    }

    public String getModelId() {
        return modelId;
    }

    public static class Builder {

        private String clientId;
        private String clientSecret;
        private String firmwareVersion;
        private String extraInfo;
        private String modelId;

        public Builder setClientId(String clientId) {
            this.clientId = clientId;
            return this;
        }

        public Builder setClientSecret(String clientSecret) {
            this.clientSecret = clientSecret;
            return this;
        }

        public Builder setFirmwareVersion(String firmwareVersion) {
            this.firmwareVersion = firmwareVersion;
            return this;
        }

        public Builder setExtraInfo(String extraInfo) {
            this.extraInfo = extraInfo;
            return this;
        }

        public Builder setModelId(String modelId) {
            this.modelId = modelId;
            return this;
        }

        public FrameworkSettings build() {
            if (clientId == null)
                throw new RuntimeException("ClientId can't be null!");

            return new FrameworkSettings(this);
        }
    }
}
```