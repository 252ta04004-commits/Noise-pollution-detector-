#include <stdio.h>

int main() {
    float noiseLevel;

    printf("====================================\n");
    printf("       NOISE POLLUTION DETECTOR\n");
    printf("====================================\n");

    printf("Enter noise level in decibels (dB): ");
    scanf("%f", &noiseLevel);

    printf("\nNoise Level: %.2f dB\n", noiseLevel);

    if (noiseLevel <= 50) {
        printf("Status: Normal\n");
        printf("Noise pollution level is low.\n");
    }
    else if (noiseLevel <= 70) {
        printf("Status: Moderate\n");
        printf("Noise level is slightly high.\n");
    }
    else if (noiseLevel <= 90) {
        printf("Status: High\n");
        printf("WARNING: High noise pollution detected!\n");
    }
    else {
        printf("Status: Very High\n");
        printf("WARNING: Excessive noise pollution detected!\n");
        printf("Please reduce the noise level.\n");
    }

    printf("====================================\n");

    return 0;
}
