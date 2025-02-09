## Changing controllers

When changing from Joystick controllers to Xbox controllers, the code will also change. 


* change all Joystick objects to Xbox 
     * ex) Before: private final CommandJoystick joystick = new CommandJoystick(0);
     * ex) After: private final CommandXBox XBox = new CommandXBox(0);

* Change configuration bindings
     * For the Joystick controller the button mapping commands are coded using the line:
          ex) joystick.button(4).onTrue(coralManipulator.stopCoral());
                          
                 - On the Joystick controller, each button is numbered, thus, the number of the button can be put in
     * On an Xbox controller, the buttons are mapped differently:

                 - before you code, you need to check on FRC driver station which number each button on the xbox controller corresponds to so you have the values to input into your code.

                 - For the main 4 letter buttons (X, Y, B, A) (using motor named coral):
                          -  Xbox.button(#).onTrue(coralManipulator.stopCoral());
           
                 - For the main pov buttons (using the motor named pivot):
                          -  Xbox.povCenter().onTrue(coralManipulator.pivotCenter());
                          -  Xbox.povLeft().onTrue(coralManipulator.pivotLeft());
                          -  Xbox.povRight().onTrue(coralManipulator.pivotRight());
                          -  Xbox.povUp().onTrue(coralManipulator.pivotUp());
                          -  Xbox.povDown().onTrue(coralManipulator.pivotDown());

                 - For the joysticks (using motor named coral):
                          -  Xbox.axisGreaterThan().whileTrue(coralManipulator.stopCoral()); (up)
                                 - inside the first set of parenthesis, there should be two values. One for threshold and one for axis. The threshold is so that even if you press the button a little it will set to the point. The axis will be which direction you are moving the joystick in. ex) (2, 0)
                          -  Xbox.axisLessThan().whileTrue(coralManipulator.stopCoral()); (down)
