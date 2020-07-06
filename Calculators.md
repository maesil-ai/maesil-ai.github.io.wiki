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
 * TfLiteConverterCalculator
 * TfLiteInferenceCalculator
 * TfLiteTensorsToDetections
 * SsdAnchorsCalculator
 * NonMaxSuppressionCalculator
 * DetectionLabelIDToText
 * DetectionLetterboxRemovalCalculator
 * DetectionsToRenderDataCalculator
 * AnnotationOverlayCalculator