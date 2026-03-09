# gRPC Design — TaskFlow

I also designed gRPC service definition for internal communication.

gRPC uses Protocol Buffers.

syntax = "proto3";

package taskflow;

service TaskService {
  rpc CreateTask (CreateTaskRequest) returns (Empty);
  rpc GetTask (GetTaskRequest) returns (TaskResponse);
}

message CreateTaskRequest {
  string title = 1;
  string project_id = 2;
}

message GetTaskRequest {
  string id = 1;
}

message TaskResponse {
  string id = 1;
  string title = 2;
  string status = 3;
}

message Empty {}

Reason:

gRPC is faster than REST and useful for microservices.