# FaceDetection Calculators
 1. ImageTransformation
    - 이미지를 가로, 세로 크기 조정, 회전 기능
    - Input:
        - IMAGE: 입력 이미지를 나타내는 ImageFrame
        - IMAGE_GPU: 입력 이미지를 나타내는 GpuBuffer
        - ROTATION_DEGREES(optional): 반 시계 방향 회전 각도
    - Output:
        - IMAGE, IMAGE_GPU
        - LETTERBOX_PADDING(optional): padding 조절
        ```
            node: {
            calculator: "ImageTransformationCalculator"
            input_stream: "IMAGE_GPU:throttled_input_video"
            output_stream: "IMAGE_GPU:transformed_input_video"
            output_stream: "LETTERBOX_PADDING:letterbox_padding"
            node_options: {
                [type.googleapis.com/mediapipe.ImageTransformationCalculatorOptions] {
                output_width: 128
                output_height: 128
                scale_mode: FIT
                }
            }
        }
        ```
 2. TfLiteConverterCalculator
    - GPU에서 변환 된 이미지를 Tensor로 변환
    ```
        node {
        calculator: "TfLiteConverterCalculator"
        input_stream: "IMAGE_GPU:transformed_input_video"
        output_stream: "TENSORS_GPU:image_tensor"
        }
    ```
 3. TfLiteInferenceCalculator
    - Image Tensor를 가져와서 TensorFlowLite 모델을 실행
    - ex: Boxes, keyPoints를 나타내는 vector of tensors
    ```
        node {
        calculator: "TfLiteInferenceCalculator"
        input_stream: "TENSORS_GPU:image_tensor"
        output_stream: "TENSORS_GPU:detection_tensors"
        node_options: {
            [type.googleapis.com/mediapipe.TfLiteInferenceCalculatorOptions] {
            model_path: "mediapipe/models/face_detection_front.tflite"
            }
        }
    }
    ```
 4. TfLiteTensorsToDetections
    - TensorFlowLite 모델에 의해 생성 된 detecion tensor를 디코딩
    ```
       node {
        calculator: "TfLiteTensorsToDetectionsCalculator"
        input_stream: "TENSORS_GPU:detection_tensors"
        input_side_packet: "ANCHORS:anchors"
        output_stream: "DETECTIONS:detections"
        node_options: {
            [type.googleapis.com/mediapipe.TfLiteTensorsToDetectionsCalculatorOptions] {
            num_classes: 1
            num_boxes: 896
            num_coords: 16
            box_coord_offset: 0
            keypoint_coord_offset: 4
            num_keypoints: 6
            num_values_per_keypoint: 2
            sigmoid_score: true
            score_clipping_thresh: 100.0
            reverse_output_order: true
            x_scale: 128.0
            y_scale: 128.0
            h_scale: 128.0
            w_scale: 128.0
            min_score_thresh: 0.5
            }
        }
    } 
    ```
 5. SsdAnchorsCalculator
    - SSD anchor vector를 포함하는 단면 패킷 생성
    ```
        node {
        calculator: "SsdAnchorsCalculator"
        output_side_packet: "anchors"
        node_options: {
            [type.googleapis.com/mediapipe.SsdAnchorsCalculatorOptions] {
            num_layers: 4
            min_scale: 0.1484375
            max_scale: 0.75
            input_size_height: 128
            input_size_width: 128
            anchor_offset_x: 0.5
            anchor_offset_y: 0.5
            strides: 8
            strides: 16
            strides: 16
            strides: 16
            aspect_ratios: 1.0
            fixed_anchor_size: true
            }
        }
    }
    ```
 6. NonMaxSuppressionCalculator
    - 과도한 detection을 제거하기 위해 사용
 7. DetectionsToRenderDataCalculator
    - Converts the detections to drawing primitives for annotation overlay(DetectionsToRenderDataCalculator)
    ```
        node {
        calculator: "DetectionsToRenderDataCalculator"
        input_stream: "DETECTIONS:output_detections"
        output_stream: "RENDER_DATA:render_data"
        node_options: {
            [type.googleapis.com/mediapipe.DetectionsToRenderDataCalculatorOptions] {
            thickness: 4.0
            color { r: 255 g: 0 b: 0 }
            }
        }
    }
    ```
 8. AnnotationOverlayCalculator
    - Draws annotations and overlays them on top of the input images.(AnnotationOverlayCalculator)
    ```
        node {
        calculator: "AnnotationOverlayCalculator"
        input_stream: "IMAGE_GPU:throttled_input_video"
        input_stream: "render_data"
        output_stream: "IMAGE_GPU:output_video"
    }
    ```