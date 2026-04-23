// Vedika Patel - 240390107035

import javafx.application.Application;
import javafx.scene.Scene;
import javafx.scene.control.Button;
import javafx.scene.control.Slider;
import javafx.scene.layout.Pane;
import javafx.scene.layout.HBox;
import javafx.scene.shape.Circle;
import javafx.stage.Stage;
import javafx.animation.AnimationTimer;

public class BouncingBallApp extends Application {

    double dx = 3; // speed
    boolean running = false;

    @Override
    public void start(Stage stage) {

        Pane pane = new Pane();

        Circle ball = new Circle(20);
        ball.setCenterX(100);
        ball.setCenterY(150);

        pane.getChildren().add(ball);

        // Buttons
        Button startBtn = new Button("Start");
        Button stopBtn = new Button("Stop");

        // Slider (speed control)
        Slider slider = new Slider(1, 10, 3);

        HBox controls = new HBox(10, startBtn, stopBtn, slider);
        controls.setLayoutY(10);
        controls.setLayoutX(10);

        pane.getChildren().add(controls);

        // Animation
        AnimationTimer timer = new AnimationTimer() {
            @Override
            public void handle(long now) {

                if (!running) return;

                dx = slider.getValue();

                ball.setCenterX(ball.getCenterX() + dx);

                // get width dynamically (resizable window support)
                double width = pane.getWidth();

                if (ball.getCenterX() <= 20 || ball.getCenterX() >= width - 20) {
                    dx = -dx;
                    slider.setValue(Math.abs(dx));
                }
            }
        };

        startBtn.setOnAction(e -> {
            running = true;
            timer.start();
        });

        stopBtn.setOnAction(e -> {
            running = false;
        });

        Scene scene = new Scene(pane, 500, 300);
        stage.setTitle("Bouncing Ball App");
        stage.setScene(scene);
        stage.show();
    }

    public static void main(String[] args) {
        launch(args);
    }
}
