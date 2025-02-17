### Soft limits 
**To make soft limits for the spark maxes you first need to make a soft limit config, like this:**
SoftLimitConfig softLimitConfig = new SoftLimitConfig();

**then you enable both configs for both the forward and reverse soft limits**

    softLimitConfig.forwardSoftLimitEnabled(true); //enables the forward soft limit
    softLimitConfig.reverseSoftLimitEnabled(true); //enables the reverse soft limit

**Here you set the values for both soft limits. *Keep in mind that spark maxes don't use tick and instead keep track of the position of the motor in revolutions.**

    softLimitConfig.forwardSoftLimit(0); //sets the forward soft limit to 0 rotations
    softLimitConfig.reverseSoftLimit(20); //sets the reverse soft limit to 20 rotations

**Then now we are just applying the config**

    //applies the soft limit configuration to the motor controller
    config.apply(softLimitConfig);

    //configures the motor controller with the specified configuration
    deepHang.configure(config, ResetMode.kResetSafeParameters, PersistMode.kPersistParameters);

### Hard limits 
**Here we are making a config object for the hard limits**

LimitSwitchConfig limitSwithConfig = new LimitSwitchConfig();

**This is where we are saying what type we want, either normally closed or normally open. *Generally we would want to use normally closed since it is more safe as when the circuit is stopped when it is normally open and not being pressed, the limit switch will not work anymore, but that is not the case for normally closed.**

    limitSwithConfig.forwardLimitSwitchType(Type.kNormallyClosed);
    limitSwithConfig.reverseLimitSwitchType(Type.kNormallyClosed);

**This is where we are saying what the limit switches are so we can use them later in the code.**

    upperLimit = motorE.getForwardLimitSwitch();
    lowerLimit = motorE.getReverseLimitSwitch();

**Then we just apply the config**

config.apply(limitSwithConfig);


