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


****This is not all needed for the hard limits, you still need to say what will happen if they are pressed. One way is to keep checking in periodic to see if the limit switches are pressed, this works, but there is another method that could be done that uses the command-based programming that wpilib has. Instead you can make 2 methods that return a boolean of whether or not the limit switch is pressed, and make it so whatever action we want to do will only work when the limit switch isn't being pressed.****

## **Here is the first method in periodic**

public void periodic() {
    // This method will be called once per scheduler run

    if(lowerLimit.isPressed()) {
      setSpeed(0);
    }

    if(upperLimit.isPressed()) {
      setSpeed(0);
      resetEncoder(); //tells the encoder that the current position is the zero position
    }
}

## **Here is the second method using the command based programming**
**These are the 2 methods that return boolean values**

  public boolean isFWDPressed(){
    return upperLimit.isPressed();
  }

  public boolean isREVPressed(){
    return lowerLimit.isPressed();
  }

**Then here are the commands for moving the motor**

public Command moveElevatorUp() {
      return this.runOnce(()->{
           if (input < 0  && (!this.isFWDPressed())){
            motorE.set(input * 0.3);
         }
        });
    }

    public Command moveElevatorDown() {
      return this.runOnce(()->{
          // if (input > 0 && (!this.isREVPressed())){
            motorE.set(input * 0.3);
          // }
        });
    }

**Don't worry about the input part that is for something else**

**Then in configure bindings we bind the commands. *Keep in mind that we want to use whileTrue because there is a if statement and it has to be continuously checking it.**

 elevatorController.axisGreaterThan(5, 0.1).whileTrue(elevator.moveElevator()); // If joystick is above 0.1, move up 
 elevatorController.axisLessThan(5, -0.1).whileTrue(elevator.moveElevator()); // If joystick is below -0.1 move down

