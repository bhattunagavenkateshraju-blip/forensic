# forensic
a tool to rebuild sequence  of events in a order that helps to investigate the issue based on time stamps
// Log file sorting and analysis utility
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
typedef struct {
    char timestamp[25];
    char level[10];
    char message[250];
} LogEntry;
int load_logs_from_file(FILE *fp, LogEntry logs[]);
int file_loader(LogEntry logs[], int *log_count) {
    char filename[200];
    printf("Enter your file path: ");
    scanf("%199s", filename);
    FILE *fp = fopen(filename, "r");
    if (fp == NULL) {
        printf("File not found.\n");
        *log_count = 0;
        return 0;
    }
    *log_count = load_logs_from_file(fp, logs);
    fclose(fp);
    return 1;
}
int load_logs_from_file(FILE *fp, LogEntry logs[]) {
    char line[350], timestamp[50], level[50], message[250];
    int i = 0;
    while (fgets(line, sizeof(line), fp)) {
        if (sscanf(line, "%24[^,],%9[^,],%249[^\n]", timestamp, level, message) == 3) {
            strncpy(logs[i].timestamp, timestamp, sizeof(logs[i].timestamp) - 1);
            logs[i].timestamp[sizeof(logs[i].timestamp) - 1] = '\0';
            strncpy(logs[i].level, level, sizeof(logs[i].level) - 1);
            logs[i].level[sizeof(logs[i].level) - 1] = '\0';
            strncpy(logs[i].message, message, sizeof(logs[i].message) - 1);
            logs[i].message[sizeof(logs[i].message) - 1] = '\0';
            i++;
            if (i >= 100) {
                break;
            }
        }
    }
    return i;
}
void sort_logs_by_timestamp(LogEntry logs[], int log_count) {
    LogEntry temp;
    for (int i = 0; i < log_count - 1; i++) {
        for (int j = i + 1; j < log_count; j++) {
            if (strcmp(logs[i].timestamp, logs[j].timestamp) > 0) {
                temp = logs[i];
                logs[i] = logs[j];
                logs[j] = temp;
            }
        }
    }
}
void display_timeline(LogEntry logs[], int log_count) {
    for (int i = 0; i < log_count; i++) {
        printf("[%s] %s: %s\n", logs[i].timestamp, logs[i].level, logs[i].message);
    }
}
void search_by_keyword(LogEntry logs[], int log_count, const char *keyword) {
    for (int i = 0; i < log_count; i++) {
        if (strstr(logs[i].message, keyword) != NULL) {
            printf("[%s] %s: %s\n", logs[i].timestamp, logs[i].level, logs[i].message);
        }
    }
}
void filter_by_log_level(LogEntry logs[], int log_count, const char *level) {
    for (int i = 0; i < log_count; i++) {
        if (strcmp(logs[i].level, level) == 0) {
            printf("[%s] %s: %s\n", logs[i].timestamp, logs[i].level, logs[i].message);
        }
    }
}
void generate_log_statistics(LogEntry logs[], int log_count) {
    int cri_count = 0, err_count = 0, inf_count = 0, war_count = 0, de_count = 0;
    for (int i = 0; i < log_count; i++) {
        if (strcmp(logs[i].level, "INFO") == 0) {
            inf_count++;
        } else if (strcmp(logs[i].level, "WARNING") == 0) {
            war_count++;
        } else if (strcmp(logs[i].level, "ERROR") == 0) {
            err_count++;
        } else if (strcmp(logs[i].level, "DEBUG") == 0) {
            de_count++;
        } else if (strcmp(logs[i].level, "CRITICAL") == 0) {
            cri_count++;
        }
    }
    printf("TOTAL logs: %d\n", log_count);
    printf("INFO: %d\n", inf_count);
    printf("WARNING: %d\n", war_count);
    printf("ERROR: %d\n", err_count);
    printf("DEBUG: %d\n", de_count);
    printf("CRITICAL: %d\n", cri_count);
}

int main() {
    int ch;
    LogEntry logs[100];
    int log_count = 0;
    while (1) {
        printf("\nMenu:\n");
        printf("1. Load log file\n");
        printf("2. Display timeline\n");
        printf("3. Sort logs by timestamp\n");
        printf("4. Search by keyword\n");
        printf("5. Filter by log level\n");
        printf("6. Generate log statistics\n");
        printf("7. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &ch);
        if (ch == 1) {
            file_loader(logs, &log_count);
        } else if (ch == 2) {
            display_timeline(logs, log_count);
        } else if (ch == 3) {
            sort_logs_by_timestamp(logs, log_count);
            printf("Logs sorted by timestamp.\n");
        } else if (ch == 4) {
            char keyword[100];
            printf("Enter keyword to search: ");
            scanf("%99s", keyword);
            search_by_keyword(logs, log_count, keyword);
        } else if (ch == 5) {
            char level[10];
            printf("Enter log level to filter: ");
            scanf("%9s", level);
            filter_by_log_level(logs, log_count, level);
        } else if (ch == 6) {
            generate_log_statistics(logs, log_count);
        } else if (ch == 7) {
            printf("Exiting...\n");
            break;
        } else {
            printf("Invalid. Try again.\n");
        }
    }
    return 0;
}
