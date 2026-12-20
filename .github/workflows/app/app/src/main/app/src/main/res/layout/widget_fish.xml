package com.cobs.balik

import android.Manifest
import android.app.Notification
import android.app.NotificationChannel
import android.app.NotificationManager
import android.app.PendingIntent
import android.appwidget.AppWidgetManager
import android.appwidget.AppWidgetProvider
import android.content.BroadcastReceiver
import android.content.ComponentName
import android.content.Context
import android.content.Intent
import android.content.pm.PackageManager
import android.graphics.drawable.Icon
import android.os.Build
import android.widget.RemoteViews
import android.widget.Toast
import androidx.work.ExistingPeriodicWorkPolicy
import androidx.work.PeriodicWorkRequestBuilder
import androidx.work.Worker
import androidx.work.WorkerParameters
import java.util.concurrent.TimeUnit

/** Balığın durumu. Süreleri (dakika) buradan değiştirebilirsin. */
object FishState {
    const val HUNGRY_AFTER_MIN = 240L      // 4 saat: acıkıyor
    const val STARVING_AFTER_MIN = 480L    // 8 saat: çok aç
    const val NOTIFY_AFTER_MIN = 300L      // 5 saat: ilk bildirim
    const val NOTIFY_REPEAT_MIN = 180L     // sonra 3 saatte bir hatırlat

    private fun prefs(c: Context) = c.getSharedPreferences("fish", Context.MODE_PRIVATE)

    fun lastFed(c: Context): Long {
        val p = prefs(c)
        var t = p.getLong("fed", 0L)
        if (t == 0L) {
            t = System.currentTimeMillis()
            p.edit().putLong("fed", t).apply()
        }
        return t
    }

    fun feed(c: Context) {
        prefs(c).edit()
            .putLong("fed", System.currentTimeMillis())
            .putLong("notified", 0L)
            .apply()
    }

    fun minutesSinceFed(c: Context): Long =
        (System.currentTimeMillis() - lastFed(c)) / 60000

    fun minutesSinceNotified(c: Context): Long {
        val t = prefs(c).getLong("notified", 0L)
        return if (t == 0L) Long.MAX_VALUE else (System.currentTimeMillis() - t) / 60000
    }

    fun setNotified(c: Context) {
        prefs(c).edit().putLong("notified", System.currentTimeMillis()).apply()
    }
}

class FishWidget : AppWidgetProvider() {

    override fun onUpdate(c: Context, mgr: AppWidgetManager, ids: IntArray) {
        ids.forEach { mgr.updateAppWidget(it, build(c)) }
        HungerWorker.schedule(c)
    }

    override fun onEnabled(c: Context) {
        HungerWorker.schedule(c)
    }

    companion object {
        fun updateAll(c: Context) {
            val mgr = AppWidgetManager.getInstance(c)
            val ids = mgr.getAppWidgetIds(ComponentName(c, FishWidget::class.java))
            ids.forEach { mgr.updateAppWidget(it, build(c)) }
        }

        fun feedIntent(c: Context): PendingIntent = PendingIntent.getBroadcast(
            c, 0, Intent(c, FeedReceiver::class.java),
            PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
        )

        private fun ago(min: Long) = when {
            min < 1 -> "az önce"
            min < 60 -> "$min dk önce"
            else -> "${min / 60} sa önce"
        }

        fun build(c: Context): RemoteViews {
            val min = FishState.minutesSinceFed(c)
            val (fish, status) = when {
                min < FishState.HUNGRY_AFTER_MIN -> R.drawable.fish_happy to "Mutlu 😊"
                min < FishState.STARVING_AFTER_MIN -> R.drawable.fish_hungry to "Acıkıyor 😕"
                else -> R.drawable.fish_hungry to "Çok aç! 😭"
            }
            return RemoteViews(c.packageName, R.layout.widget_fish).apply {
                setImageViewResource(R.id.fish1, fish)
                setImageViewResource(R.id.fish2, fish)
                setTextViewText(R.id.status, status)
                setTextViewText(R.id.last_fed, "Son yem: ${ago(min)}")
                setOnClickPendingIntent(R.id.feed_btn, feedIntent(c))
            }
        }
    }
}

/** Widget'taki ve bildirimdeki "Besle" butonu. */
class FeedReceiver : BroadcastReceiver() {
    override fun onReceive(c: Context, i: Intent) {
        FishState.feed(c)
        c.getSystemService(NotificationManager::class.java).cancel(1)
        FishWidget.updateAll(c)
        Toast.makeText(c, "Nom nom 🐟", Toast.LENGTH_SHORT).show()
    }
}

/** 15 dakikada bir çalışır: widget'ı yeniler, balık açsa bildirim atar. */
class HungerWorker(ctx: Context, p: WorkerParameters) : Worker(ctx, p) {

    override fun doWork(): Result {
        val c = applicationContext
        FishWidget.updateAll(c)
        if (FishState.minutesSinceFed(c) >= FishState.NOTIFY_AFTER_MIN &&
            FishState.minutesSinceNotified(c) >= FishState.NOTIFY_REPEAT_MIN
        ) notifyHungry(c)
        return Result.success()
    }

    private fun notifyHungry(c: Context) {
        if (Build.VERSION.SDK_INT >= 33 &&
            c.checkSelfPermission(Manifest.permission.POST_NOTIFICATIONS) != PackageManager.PERMISSION_GRANTED
        ) return

        val nm = c.getSystemService(NotificationManager::class.java)
        nm.createNotificationChannel(
            NotificationChannel("hunger", "Balık açlık", NotificationManager.IMPORTANCE_DEFAULT)
        )
        val open = PendingIntent.getActivity(
            c, 1, Intent(c, MainActivity::class.java), PendingIntent.FLAG_IMMUTABLE
        )
        val feed = Notification.Action.Builder(
            Icon.createWithResource(c, R.drawable.fish_happy), "Besle", FishWidget.feedIntent(c)
        ).build()
        val hours = FishState.minutesSinceFed(c) / 60
        val n = Notification.Builder(c, "hunger")
            .setSmallIcon(R.drawable.fish_happy)
            .setContentTitle("Balığın aç! 🐟")
            .setContentText("$hours saattir yem yemedi. Hadi besle!")
            .setContentIntent(open)
            .addAction(feed)
            .setAutoCancel(true)
            .build()
        nm.notify(1, n)
        FishState.setNotified(c)
    }

    companion object {
        fun schedule(c: Context) {
            val req = PeriodicWorkRequestBuilder<HungerWorker>(15, TimeUnit.MINUTES).build()
            androidx.work.WorkManager.getInstance(c)
                .enqueueUniquePeriodicWork("hunger", ExistingPeriodicWorkPolicy.KEEP, req)
        }
    }
}
