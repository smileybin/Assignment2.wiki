Welcome to the Assignment2 wiki!
Stat의 정보를 가져오는데에는 stat() function이 필요하고

int stat(const char* path, struct stat* buf)로 사용합니다.

path는 file의 경로, buf는 파일의 정보가 들어가는 구조체 포인터를 의미합니다.

struct stat {

dev_t st_dev; /* device */

ino_t st_ino; /* inode */

mode_t st_mode; /* protection */

nlink_t st_nlink; /* number of hard links */

uid_t st_uid; /* user ID of owner */

gid_t st_gid; /* group ID of owner */

dev_t st_rdev; /* device type (if inode device) */

off_t st_size; /* total size, in bytes */

blksize_t st_blksize; /* blocksize for filesystem I/O */

blkcnt_t st_blocks; /* number of blocks allocated */

time_t st_atime; /* time of last access */

time_t st_mtime; /* time of last modification */

time_t st_ctime; /* time of last change */

};

시간을 가져오는 함수는 localtime()을 사용합니다.

struct tm {

int tm_sec; /* Seconds */

int tm_min; /* Minutes */

int tm_hour; /* Hour (0--23) */

int tm_mday; /* Day of month (1--31) */

int tm_mon; /* Month (0--11) */

int tm_year; /* Year (calendar year minus 1900) */

int tm_wday; /* Weekday (0--6; Sunday = 0) */

int tm_yday; /* Day of year (0--365) */

int tm_isdst; /* 0 if daylight savings time is not in effect) */

};